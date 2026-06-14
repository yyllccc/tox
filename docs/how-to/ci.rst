.. _howto-cicd:

###########################################
 CI/CD pipeline integration best practices
###########################################

This guide collects production-grade recipes for running tox in continuous integration. It covers multi-environment
matrices with the :pypi:`tox-gh` plugin, caching the ``.tox`` directory and the package-download cache, generating and
uploading coverage to `Codecov <https://about.codecov.io/>`__, and wiring up failure notifications. Complete,
copy-pasteable workflow files are provided at the end.

All configuration uses **tox 4.x syntax**. In particular, this guide uses the :pypi:`tox-gh` plugin and its ``[gh]``
configuration table — *not* the legacy ``tox-gh-actions`` plugin and its ``[gh-actions]`` table, which only targets tox
3 and is unmaintained for tox 4.

.. seealso::

   For the minimal "just run tox in CI" snippets (without coverage, caching, or notifications), see
   :ref:`howto-ci`. For every configuration key referenced below, see :doc:`/reference/config`.

We recommend installing tox with `uv <https://docs.astral.sh/uv/>`__ for fast, reproducible setup, and adding
:pypi:`tox-uv` so uv also replaces pip *inside* the tox environments.

.. note::

   The examples below reference GitHub Actions with readable major-version tags (``@v6``, ``@v8``, ...). For
   supply-chain safety, the tox project itself pins every action to a full commit SHA and lets Dependabot bump them
   (see :gh:`.github/workflows/check.yaml <tox-dev/tox/blob/main/.github/workflows/check.yaml>`). Adopt the same
   practice in production.

.. ------------------------------------------------------------------------------------------

*****************************************
 Multi-environment testing with tox-gh
*****************************************

The :pypi:`tox-gh` plugin maps the Python interpreter provided by the CI runner to the tox environments that should run
on it. You keep a single matrix axis (the Python version) in your workflow, and tox-gh selects the matching tox
environments from your :ref:`env_list` — no need to duplicate the version list or hand-write ``-e`` selectors.

Configure the mapping in the ``[gh]`` table. The left-hand side is the runner's ``major.minor`` version; the right-hand
side is a comma-separated list of tox environments to run for it:

.. code-block:: ini

    # tox.ini  (the [gh] table is read by the tox-gh plugin)
    [gh]
    python =
        3.14 = 3.14
        3.13 = 3.13
        3.12 = 3.12, type
        3.11 = 3.11
        3.10 = 3.10, type-min

With that mapping, a runner on Python 3.12 executes the ``3.12`` and ``type`` environments, while a 3.10 runner executes
``3.10`` and ``type-min``. The GitHub Actions workflow only needs the Python matrix and a bare ``tox`` invocation:

.. code-block:: yaml

    # .github/workflows/ci.yml
    name: ci
    on: [push, pull_request]

    permissions:
      contents: read

    jobs:
      test:
        runs-on: ubuntu-latest
        strategy:
          fail-fast: false
          matrix:
            py: ["3.14", "3.13", "3.12", "3.11", "3.10"]
        steps:
          - uses: actions/checkout@v6
          - uses: actions/setup-python@v5
            with:
              python-version: ${{ matrix.py }}
          # Install tox + plugins INTO the matrix interpreter so tox-gh detects the right version.
          - run: python -m pip install --upgrade tox tox-gh tox-uv
          - run: tox run            # tox-gh narrows env_list to the environments mapped for ${{ matrix.py }}

.. important::

   Install tox into the **same interpreter** that ``setup-python`` provisioned (as shown above with ``python -m pip
   install``). tox-gh keys off the version of the interpreter tox runs under; if you install tox with a different
   managed Python (for example ``uv tool install tox`` pinned to 3.14), every matrix leg would be detected as 3.14.

.. note::

   **Plugin-free alternative.** If you prefer not to add a plugin — or your configuration lives in ``tox.toml`` /
   ``pyproject.toml`` — drive the matrix explicitly with ``tox run -e``. This is exactly what the tox project does in
   its own CI:

   .. code-block:: yaml

       - run: tox run -e ${{ matrix.py }}

   Both approaches are valid tox 4.x. Use ``tox-gh`` when one runner version should fan out to several environments;
   use the explicit selector when the mapping is one-to-one.

GitLab CI
=========

GitLab has no tox-gh equivalent, so express the matrix with ``parallel:matrix`` and select the environment with ``tox
run -e``:

.. code-block:: yaml

    # .gitlab-ci.yml
    test:
      image: python:${PY}
      variables:
        PIP_DISABLE_PIP_VERSION_CHECK: "1"
      parallel:
        matrix:
          - PY: ["3.14", "3.13", "3.12", "3.11", "3.10"]
      before_script:
        - python -m pip install --upgrade tox tox-uv
      script:
        - tox run -e ${PY}

The ``image: python:${PY}`` line pulls the matching official Python image for each matrix value, so the requested
interpreter is always present.

.. ------------------------------------------------------------------------------------------

*********************************************
 Caching the .tox directory and tool caches
*********************************************

Re-creating virtual environments and re-downloading dependencies on every run is the largest avoidable cost in a tox
pipeline. There are two complementary caches.

Cache the .tox directory
========================

tox stores each environment under ``.tox/<env_name>``. Caching this directory lets unchanged environments be reused
verbatim. The cache **key must change whenever dependencies change**, otherwise tox restores a stale environment and
then immediately recreates it (tox tracks a config hash per environment and recreates on mismatch — caching only helps
when the key tracks the same inputs):

.. code-block:: yaml

    - uses: actions/cache@v5
      with:
        path: .tox
        key: tox-${{ runner.os }}-py${{ matrix.py }}-${{ hashFiles('pyproject.toml', 'tox.toml', 'tox.ini', 'uv.lock') }}
        restore-keys: |
          tox-${{ runner.os }}-py${{ matrix.py }}-
          tox-${{ runner.os }}-

The ``restore-keys`` fall back to a recent environment for the same OS/Python when the exact key misses, so tox only has
to install the *changed* dependencies on top.

.. warning::

   A ``.tox`` virtualenv bakes **absolute paths** into its activation scripts and console-script shebangs. Restoring it
   onto a runner with a different workspace path (or a different OS image) produces a broken environment. Key the cache
   on ``runner.os`` (and ideally the runner image tag), and never share a ``.tox`` cache across operating systems.

Cache the download cache (recommended)
======================================

Caching the package manager's *download* cache is more robust than caching ``.tox`` because it is path-independent and
survives dependency changes (only the deltas are re-fetched). With :pypi:`tox-uv`, let ``setup-uv`` manage the uv cache:

.. code-block:: yaml

    - uses: astral-sh/setup-uv@v8
      with:
        enable-cache: true
        cache-dependency-glob: |
          pyproject.toml
          uv.lock

If you use plain pip inside tox instead, cache pip's directory directly:

.. code-block:: yaml

    - uses: actions/cache@v5
      with:
        path: ~/.cache/pip
        key: pip-${{ runner.os }}-${{ hashFiles('pyproject.toml') }}

On GitLab, cache ``.tox`` and the uv cache per branch:

.. code-block:: yaml

    test:
      variables:
        UV_CACHE_DIR: .uv-cache
      cache:
        key:
          files: [pyproject.toml, uv.lock]
        paths:
          - .tox
          - .uv-cache

.. ------------------------------------------------------------------------------------------

*******************************************
 Coverage reports and Codecov integration
*******************************************

Produce machine-readable coverage and test-result reports from tox, then upload them. Configure :pypi:`pytest-cov` (or
:pypi:`coverage`) to emit a Cobertura/Coverage **XML** report and pytest to emit a **JUnit XML** report:

.. tab:: TOML

    .. code-block:: toml

         env_list = ["3.14", "3.13", "3.12", "coverage"]

         [env_run_base]
         deps = ["pytest", "pytest-cov"]
         set_env.COVERAGE_FILE = { replace = "env", name = "COVERAGE_FILE", default = "{work_dir}{/}.coverage.{env_name}" }
         commands = [
             [
                 "pytest",
                 "--cov", "{env_site_packages_dir}{/}my_pkg",
                 "--cov-report", "xml:{work_dir}{/}coverage.{env_name}.xml",
                 "--cov-report", "term-missing",
                 "--junitxml", "{work_dir}{/}junit.{env_name}.xml",
                 { replace = "posargs", default = ["tests"], extend = true },
             ],
         ]

         [env.coverage]
         skip_install = true
         deps = ["coverage[toml]"]
         depends = ["3.*"]
         commands = [
             ["coverage", "combine"],
             ["coverage", "xml", "-o", "{work_dir}{/}coverage.xml"],
             ["coverage", "report", "--fail-under=90"],
         ]

.. tab:: INI

    .. code-block:: ini

         [tox]
         env_list = 3.14, 3.13, 3.12, coverage

         [testenv]
         deps =
             pytest
             pytest-cov
         set_env =
             COVERAGE_FILE = {env:COVERAGE_FILE:{work_dir}{/}.coverage.{env_name}}
         commands =
             pytest \
                 --cov "{env_site_packages_dir}{/}my_pkg" \
                 --cov-report "xml:{work_dir}{/}coverage.{env_name}.xml" \
                 --cov-report term-missing \
                 --junitxml "{work_dir}{/}junit.{env_name}.xml" \
                 {posargs:tests}

         [testenv:coverage]
         skip_install = true
         deps = coverage[toml]
         depends = 3.*
         commands =
             coverage combine
             coverage xml -o "{work_dir}{/}coverage.xml"
             coverage report --fail-under=90

The ``coverage`` environment uses :ref:`depends` so it runs after all ``3.*`` test environments, then merges their
per-environment data files with ``coverage combine``. For the merge to resolve source files across the different
``.tox/<env>/lib/.../site-packages`` locations, enable parallel mode and path remapping in ``pyproject.toml``:

.. code-block:: toml

    [tool.coverage.run]
    parallel = true
    relative_files = true

    [tool.coverage.paths]
    source = ["src", ".tox*/*/lib/python*/site-packages", ".tox*/*/Lib/site-packages"]

Upload to Codecov
=================

Add upload steps after the tests run. Use ``codecov/codecov-action`` for coverage and ``codecov/test-results-action``
for the JUnit results (which power Codecov's flaky-test and failed-test views):

.. code-block:: yaml

    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v5
      with:
        token: ${{ secrets.CODECOV_TOKEN }}
        files: ./.tox/coverage.${{ matrix.py }}.xml
        flags: py${{ matrix.py }}
        fail_ci_if_error: true

    - name: Upload test results to Codecov
      if: ${{ !cancelled() }}          # also upload results when tests failed
      uses: codecov/test-results-action@v1
      with:
        token: ${{ secrets.CODECOV_TOKEN }}
        files: ./.tox/junit.${{ matrix.py }}.xml

.. note::

   Store ``CODECOV_TOKEN`` as a repository secret. It is **required** for private repositories and strongly recommended
   for public ones (tokenless uploads are rate-limited). The ``flags`` input tags each upload so Codecov can report
   coverage per Python version. Set ``fail_ci_if_error: true`` so an upload problem fails the job instead of silently
   passing.

On GitLab, there is no Codecov action — upload with the Codecov CLI, and expose the report to GitLab's own MR widget via
``artifacts:reports``:

.. code-block:: yaml

    coverage:
      stage: test
      needs: ["test"]
      script:
        - tox run -e coverage
        - curl -Os https://cli.codecov.io/latest/linux/codecov
        - chmod +x codecov
        - ./codecov upload-process -t "$CODECOV_TOKEN" -f .tox/coverage.xml
      coverage: '/TOTAL.+?(\d+\%)/'
      artifacts:
        reports:
          coverage_report:
            coverage_format: cobertura
            path: .tox/coverage.xml
          junit: .tox/junit.*.xml

The ``coverage:`` regex captures the percentage from ``coverage report`` output for the GitLab coverage badge, while
``artifacts:reports:coverage_report`` drives the line-by-line coverage annotations in merge requests.

.. ------------------------------------------------------------------------------------------

***********************
 Failure notifications
***********************

GitHub Actions
==============

GitHub already emails the commit author when a workflow fails (configurable under **Settings → Notifications**). For
team channels, add a dedicated job that runs only on failure and posts to Slack. Using a separate job with ``needs:``
keeps the notification logic out of the test matrix and fires once for the whole run:

.. code-block:: yaml

    notify:
      needs: [test]
      runs-on: ubuntu-latest
      if: failure()                    # only when a needed job failed
      steps:
        - uses: slackapi/slack-github-action@v2
          with:
            webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
            webhook-type: incoming-webhook
            payload: |
              text: ":x: *${{ github.repository }}* CI failed on ${{ github.ref_name }} — <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|view run>"

To react within an existing job instead of a separate one, gate a step with ``if: failure()`` (or ``if:
${{ failure() }}``). Note that ``failure()`` only evaluates true when an earlier step/job in the same dependency chain
has failed.

GitLab CI
=========

Use a job with ``when: on_failure`` so it runs only if an earlier stage failed, and post to Slack with ``curl``:

.. code-block:: yaml

    notify_failure:
      stage: .post
      when: on_failure
      script:
        - >
          curl -X POST -H 'Content-type: application/json'
          --data "{\"text\":\":x: Pipeline failed for $CI_PROJECT_PATH on $CI_COMMIT_REF_NAME — $CI_PIPELINE_URL\"}"
          "$SLACK_WEBHOOK_URL"

GitLab also offers built-in pipeline email and Slack/Microsoft Teams integrations under **Settings → Integrations**,
which require no pipeline changes. Use those for simple "pipeline failed" alerts and the ``when: on_failure`` job when
you need a custom payload.

.. ------------------------------------------------------------------------------------------

*********************************
 Complete example: GitHub Actions
*********************************

A full ``.github/workflows/ci.yml`` combining the tox-gh matrix, both caches, Codecov upload, and Slack failure
notification. Requires ``CODECOV_TOKEN`` and ``SLACK_WEBHOOK_URL`` repository secrets, and a ``[gh]`` table in your
``tox.ini`` (see above):

.. code-block:: yaml

    name: ci
    on:
      push:
        branches: ["main"]
      pull_request:

    permissions:
      contents: read

    env:
      FORCE_COLOR: "1"

    concurrency:
      group: ci-${{ github.ref }}
      cancel-in-progress: true

    jobs:
      test:
        name: test ${{ matrix.py }}
        runs-on: ubuntu-latest
        strategy:
          fail-fast: false
          matrix:
            py: ["3.14", "3.13", "3.12", "3.11", "3.10"]
        steps:
          - uses: actions/checkout@v6
            with:
              fetch-depth: 0          # needed for diff-cover style tools

          - uses: actions/setup-python@v5
            with:
              python-version: ${{ matrix.py }}

          - uses: astral-sh/setup-uv@v8
            with:
              enable-cache: true
              cache-dependency-glob: |
                pyproject.toml
                uv.lock

          - name: Cache .tox environments
            uses: actions/cache@v5
            with:
              path: .tox
              key: tox-${{ runner.os }}-py${{ matrix.py }}-${{ hashFiles('pyproject.toml', 'tox.toml', 'tox.ini', 'uv.lock') }}
              restore-keys: |
                tox-${{ runner.os }}-py${{ matrix.py }}-
                tox-${{ runner.os }}-

          - name: Install tox
            run: python -m pip install --upgrade tox tox-gh tox-uv

          - name: Provision environments
            run: tox run --notest          # build/install only; surfaces setup errors early

          - name: Run tests
            run: tox run --skip-pkg-install # reuse what --notest just built

          - name: Upload coverage to Codecov
            uses: codecov/codecov-action@v5
            with:
              token: ${{ secrets.CODECOV_TOKEN }}
              files: ./.tox/coverage.${{ matrix.py }}.xml
              flags: py${{ matrix.py }}
              fail_ci_if_error: true

          - name: Upload test results to Codecov
            if: ${{ !cancelled() }}
            uses: codecov/test-results-action@v1
            with:
              token: ${{ secrets.CODECOV_TOKEN }}
              files: ./.tox/junit.${{ matrix.py }}.xml

      notify:
        needs: [test]
        runs-on: ubuntu-latest
        if: failure()
        steps:
          - uses: slackapi/slack-github-action@v2
            with:
              webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
              webhook-type: incoming-webhook
              payload: |
                text: ":x: *${{ github.repository }}* CI failed on ${{ github.ref_name }} — <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|view run>"

The ``tox run --notest`` then ``tox run --skip-pkg-install`` split (used by tox's own CI) provisions every environment
in a first step — so build/install failures are reported separately from test failures — then runs the tests against
the already-built environments.

.. ------------------------------------------------------------------------------------------

******************************
 Complete example: GitLab CI
******************************

An equivalent ``.gitlab-ci.yml`` with a Python matrix, ``.tox`` + uv caching, Codecov upload, GitLab coverage/JUnit
reports, and an ``on_failure`` Slack notification. Requires ``CODECOV_TOKEN`` and ``SLACK_WEBHOOK_URL`` CI/CD
variables:

.. code-block:: yaml

    stages: [test, report]

    variables:
      FORCE_COLOR: "1"
      UV_CACHE_DIR: .uv-cache
      PIP_DISABLE_PIP_VERSION_CHECK: "1"

    .tox_cache: &tox_cache
      key:
        files: [pyproject.toml, uv.lock]
      paths:
        - .tox
        - .uv-cache

    test:
      stage: test
      image: python:${PY}
      parallel:
        matrix:
          - PY: ["3.14", "3.13", "3.12", "3.11", "3.10"]
      cache: *tox_cache
      before_script:
        - python -m pip install --upgrade tox tox-uv
      script:
        - tox run -e ${PY}
      artifacts:
        when: always
        paths:
          - .tox/coverage.*.xml
          - .tox/junit.*.xml
        reports:
          junit: .tox/junit.*.xml

    coverage:
      stage: report
      image: python:3.13
      needs: ["test"]
      cache: *tox_cache
      before_script:
        - python -m pip install --upgrade tox tox-uv
      script:
        - tox run -e coverage
        - curl -Os https://cli.codecov.io/latest/linux/codecov
        - chmod +x codecov
        - ./codecov upload-process -t "$CODECOV_TOKEN" -f .tox/coverage.xml
      coverage: '/TOTAL.+?(\d+\%)/'
      artifacts:
        reports:
          coverage_report:
            coverage_format: cobertura
            path: .tox/coverage.xml

    notify_failure:
      stage: .post
      when: on_failure
      image: curlimages/curl:latest
      script:
        - >
          curl -X POST -H 'Content-type: application/json'
          --data "{\"text\":\":x: Pipeline failed for $CI_PROJECT_PATH on $CI_COMMIT_REF_NAME — $CI_PIPELINE_URL\"}"
          "$SLACK_WEBHOOK_URL"

.. seealso::

   - :ref:`howto-ci` — the minimal CI snippets this guide builds on.
   - :ref:`howto-docker` — run tox inside a container image for CI.
   - :doc:`/reference/config` — full reference for every configuration key used above.
