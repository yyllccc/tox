.. _ci-cd-best-practices:

################################################
 CI/CD Pipeline Integration Best Practices
################################################

This guide provides end-to-end CI/CD pipeline configuration for tox 4.x projects. It covers multi-environment
testing with the :pypi:`tox-gh` plugin, build caching strategies, coverage reporting with Codecov, and failure
notifications. All configuration examples use tox 4.x syntax.

.. seealso::

    For a quick-start overview, see :ref:`howto-ci` in the general usage guide.

.. ------------------------------------------------------------------------------------------

.. Multi-environment testing

.. ------------------------------------------------------------------------------------------

.. _cicd-tox-gh:

**********************************************
 Multi-environment testing with tox-gh
**********************************************

The :pypi:`tox-gh` plugin maps GitHub Actions matrix entries to tox environments automatically. Instead of manually
passing ``-e`` to select environments, tox-gh reads a ``[gh]`` configuration section that declares which tox
environments to run for each Python version. This keeps your CI workflow and tox configuration in sync without
duplication.

Install tox-gh alongside tox:

.. code-block:: bash

    uv tool install tox --with tox-gh --with tox-uv

.. _cicd-tox-gh-config:

tox configuration with a ``[gh]`` section
=========================================

Add a ``[gh]`` section to your tox configuration that maps Python versions to tox environment names:

.. tab:: TOML

    .. code-block:: toml

        requires = ["tox>=4"]
        env_list = ["3.13", "3.12", "3.11", "3.10"]

        [env_run_base]
        description = "run tests under {base_python}"
        deps = ["pytest>=8"]
        commands = [["pytest", "tests", { replace = "posargs", extend = true }]]

        [gh.python]
        "3.13" = ["3.13"]
        "3.12" = ["3.12"]
        "3.11" = ["3.11"]
        "3.10" = ["3.10"]

.. tab:: INI

    .. code-block:: ini

        [tox]
        requires = tox>=4
        env_list = 3.13, 3.12, 3.11, 3.10

        [testenv]
        description = run tests under {base_python}
        deps = pytest>=8
        commands = pytest tests {posargs}

        [gh]
        python =
            3.13 = 3.13
            3.12 = 3.12
            3.11 = 3.11
            3.10 = 3.10

When tox-gh detects it is running inside GitHub Actions (via the ``GITHUB_ACTIONS`` environment variable), it
automatically filters ``env_list`` to only the environments mapped to the current Python version.

.. _cicd-tox-gh-multiple-envs:

Mapping one Python version to multiple environments
===================================================

You can run several tox environments under the same Python version. This is useful for splitting unit tests,
integration tests, and linting across the matrix:

.. tab:: TOML

    .. code-block:: toml

        env_list = ["3.13", "3.12", "integration", "lint"]

        [env_run_base]
        deps = ["pytest>=8"]
        commands = [["pytest", "tests"]]

        [env.integration]
        deps = ["pytest>=8", "httpx"]
        commands = [["pytest", "tests/integration", "-m", "integration"]]

        [env.lint]
        skip_install = true
        deps = ["ruff"]
        commands = [["ruff", "check", "."]]

        [gh.python]
        "3.13" = ["3.13", "lint"]
        "3.12" = ["3.12", "integration"]

.. tab:: INI

    .. code-block:: ini

        [tox]
        requires = tox>=4
        env_list = 3.13, 3.12, integration, lint

        [testenv]
        deps = pytest>=8
        commands = pytest tests

        [testenv:integration]
        deps =
            pytest>=8
            httpx
        commands = pytest tests/integration -m integration

        [testenv:lint]
        skip_install = true
        deps = ruff
        commands = ruff check .

        [gh]
        python =
            3.13 = 3.13, lint
            3.12 = 3.12, integration

.. _cicd-github-actions:

******************************************
 GitHub Actions configuration
******************************************

.. _cicd-github-basic:

Basic multi-version testing
===========================

A minimal workflow that tests across multiple Python versions using tox-gh:

.. code-block:: yaml

    # .github/workflows/tests.yml
    name: tests
    on:
      push:
        branches: [main]
      pull_request:

    permissions:
      contents: read

    concurrency:
      group: tests-${{ github.ref }}
      cancel-in-progress: true

    jobs:
      test:
        runs-on: ubuntu-latest
        strategy:
          fail-fast: false
          matrix:
            python-version: ["3.10", "3.11", "3.12", "3.13"]
        steps:
          - uses: actions/checkout@v4
          - name: Set up Python ${{ matrix.python-version }}
            uses: actions/setup-python@v5
            with:
              python-version: ${{ matrix.python-version }}
          - name: Install uv
            uses: astral-sh/setup-uv@v5
          - name: Install tox with plugins
            run: uv tool install tox --with tox-gh --with tox-uv
          - name: Run tox
            run: tox run

With tox-gh installed, ``tox run`` (without ``-e``) automatically selects the environments mapped to the current
Python version. There is no need to pass ``-e ${{ matrix.python-version }}`` explicitly.

.. _cicd-github-full:

Full workflow with caching, coverage, and notifications
=======================================================

A production-ready workflow combining all best practices covered in this guide:

.. code-block:: yaml

    # .github/workflows/tests.yml
    name: tests
    on:
      push:
        branches: [main]
      pull_request:

    permissions:
      contents: read

    env:
      FORCE_COLOR: 1

    concurrency:
      group: tests-${{ github.ref }}
      cancel-in-progress: true

    jobs:
      test:
        runs-on: ubuntu-latest
        strategy:
          fail-fast: false
          matrix:
            python-version: ["3.10", "3.11", "3.12", "3.13"]
        steps:
          - uses: actions/checkout@v4

          - name: Set up Python ${{ matrix.python-version }}
            uses: actions/setup-python@v5
            with:
              python-version: ${{ matrix.python-version }}

          - name: Install uv
            uses: astral-sh/setup-uv@v5
            with:
              enable-cache: true
              cache-dependency-glob: "pyproject.toml"

          - name: Install tox with plugins
            run: uv tool install tox --with tox-gh --with tox-uv

          - name: Cache tox environments
            uses: actions/cache@v4
            with:
              path: .tox
              key: tox-${{ runner.os }}-${{ matrix.python-version }}-${{ hashFiles('pyproject.toml', 'tox.toml') }}
              restore-keys: |
                tox-${{ runner.os }}-${{ matrix.python-version }}-

          - name: Run tox
            run: tox run

          - name: Upload coverage to Codecov
            if: always()
            uses: codecov/codecov-action@v4
            with:
              files: .tox/coverage.${{ matrix.python-version }}.xml
              flags: unittests-${{ matrix.python-version }}
              fail_ci_if_error: false
            env:
              CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}

      notify:
        needs: test
        if: failure() && github.ref == 'refs/heads/main'
        runs-on: ubuntu-latest
        steps:
          - name: Notify on failure
            uses: actions/github-script@v7
            with:
              script: |
                const { data: checks } = await github.rest.checks.listForRef({
                  owner: context.repo.owner,
                  repo: context.repo.repo,
                  ref: context.sha,
                });
                const failed = checks.check_runs.filter(c => c.conclusion === 'failure');
                if (failed.length > 0) {
                  await github.rest.issues.createComment({
                    owner: context.repo.owner,
                    repo: context.repo.repo,
                    issue_number: context.issue.number || context.payload.pull_request?.number,
                    body: `:x: CI failed on \`${context.ref}\`. [View details](${context.serverUrl}/${context.repo.owner}/${context.repo.repo}/actions/runs/${context.runId})`,
                  });
                }

.. _cicd-github-cross-platform:

Cross-platform testing
======================

Extend the matrix to test on multiple operating systems:

.. code-block:: yaml

    jobs:
      test:
        runs-on: ${{ matrix.os }}
        strategy:
          fail-fast: false
          matrix:
            os: [ubuntu-latest, windows-latest, macos-latest]
            python-version: ["3.12", "3.13"]
        steps:
          - uses: actions/checkout@v4
          - uses: actions/setup-python@v5
            with:
              python-version: ${{ matrix.python-version }}
          - uses: astral-sh/setup-uv@v5
          - run: uv tool install tox --with tox-gh --with tox-uv
          - run: tox run

.. tip::

    Use ``skip_missing_interpreters = true`` in your tox configuration to gracefully handle missing Python versions
    on a given runner rather than failing the entire matrix.

.. _cicd-github-separate-jobs:

Separating test and check jobs
==============================

For larger projects, split testing from linting, type checking, and documentation into separate jobs. This lets
each job run in parallel and makes it easier to identify failures:

.. code-block:: yaml

    jobs:
      test:
        runs-on: ubuntu-latest
        strategy:
          fail-fast: false
          matrix:
            python-version: ["3.10", "3.11", "3.12", "3.13"]
        steps:
          - uses: actions/checkout@v4
          - uses: actions/setup-python@v5
            with:
              python-version: ${{ matrix.python-version }}
          - uses: astral-sh/setup-uv@v5
          - run: uv tool install tox --with tox-gh --with tox-uv
          - run: tox run

      check:
        runs-on: ubuntu-latest
        strategy:
          matrix:
            tox_env: [lint, type, docs]
        steps:
          - uses: actions/checkout@v4
          - uses: actions/setup-python@v5
            with:
              python-version: "3.13"
          - uses: astral-sh/setup-uv@v5
          - run: uv tool install tox --with tox-uv
          - run: tox run -e ${{ matrix.tox_env }}

.. ------------------------------------------------------------------------------------------

.. GitLab CI

.. ------------------------------------------------------------------------------------------

.. _cicd-gitlab:

******************************************
 GitLab CI configuration
******************************************

.. _cicd-gitlab-basic:

Basic GitLab CI setup
=====================

A ``.gitlab-ci.yml`` that tests across multiple Python versions:

.. code-block:: yaml

    # .gitlab-ci.yml
    default:
      image: python:3.13

    variables:
      PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"
      FORCE_COLOR: "1"

    stages:
      - test
      - coverage

    .test-template:
      stage: test
      before_script:
        - curl -LsSf https://astral.sh/uv/install.sh | sh
        - export PATH="$HOME/.local/bin:$PATH"
        - uv tool install tox --with tox-uv
      script:
        - tox run -e $PYTHON_VERSION
      cache:
        key: "tox-$PYTHON_VERSION"
        paths:
          - .tox/

    test-3.10:
      extends: .test-template
      image: python:3.10
      variables:
        PYTHON_VERSION: "3.10"

    test-3.11:
      extends: .test-template
      image: python:3.11
      variables:
        PYTHON_VERSION: "3.11"

    test-3.12:
      extends: .test-template
      image: python:3.12
      variables:
        PYTHON_VERSION: "3.12"

    test-3.13:
      extends: .test-template
      image: python:3.13
      variables:
        PYTHON_VERSION: "3.13"

.. _cicd-gitlab-coverage:

GitLab CI with coverage reporting
=================================

Add a coverage aggregation job that runs after all test environments:

.. code-block:: yaml

    coverage:
      stage: coverage
      image: python:3.13
      needs:
        - test-3.10
        - test-3.11
        - test-3.12
        - test-3.13
      before_script:
        - curl -LsSf https://astral.sh/uv/install.sh | sh
        - export PATH="$HOME/.local/bin:$PATH"
        - uv tool install tox --with tox-uv
      script:
        - tox run -e coverage
      artifacts:
        reports:
          coverage_report:
            coverage_format: cobertura
            path: coverage.xml
        expire_in: 1 week
      coverage: '/(?i)total.*? (100(?:\.0+)?\%|[1-9]?\d(?:\.\d+)?\%)$/'

.. _cicd-gitlab-parallel:

GitLab CI with parallel matrix
==============================

Use GitLab's ``parallel:matrix`` to reduce repetition:

.. code-block:: yaml

    test:
      stage: test
      parallel:
        matrix:
          - PYTHON_VERSION: ["3.10", "3.11", "3.12", "3.13"]
      image: "python:${PYTHON_VERSION}"
      before_script:
        - curl -LsSf https://astral.sh/uv/install.sh | sh
        - export PATH="$HOME/.local/bin:$PATH"
        - uv tool install tox --with tox-uv
      script:
        - tox run -e $PYTHON_VERSION
      cache:
        key: "tox-$PYTHON_VERSION"
        paths:
          - .tox/

.. ------------------------------------------------------------------------------------------

.. Build caching

.. ------------------------------------------------------------------------------------------

.. _cicd-caching:

******************************************
 Build cache configuration
******************************************

Caching tox environments between CI runs can significantly reduce build times. The ``.tox/`` directory contains
virtual environments with installed dependencies, which are expensive to recreate.

.. _cicd-caching-tox-dir:

Caching the ``.tox/`` directory
===============================

.. warning::

    Only cache ``.tox/`` when the dependency lock file has not changed. A stale cache with outdated dependencies
    can mask real issues. Always include a hash of your dependency specification in the cache key.

**GitHub Actions**:

.. code-block:: yaml

    - name: Cache tox environments
      uses: actions/cache@v4
      with:
        path: .tox
        key: tox-${{ runner.os }}-${{ matrix.python-version }}-${{ hashFiles('pyproject.toml', 'tox.toml') }}
        restore-keys: |
          tox-${{ runner.os }}-${{ matrix.python-version }}-
          tox-${{ runner.os }}-

The cache key structure uses three levels of specificity:

1. **Exact match**: OS + Python version + dependency hash — fastest, fully up-to-date.
2. **Partial restore**: OS + Python version — reuses the previous environment, tox detects changed dependencies and
   reinstalls only what is needed.
3. **Broad restore**: OS only — useful when adding a new Python version to the matrix.

**GitLab CI**:

.. code-block:: yaml

    cache:
      key: "tox-${PYTHON_VERSION}-${CI_COMMIT_REF_SLUG}"
      paths:
        - .tox/
      policy: pull-push

.. _cicd-caching-what-to-cache:

What to cache and what to exclude
=================================

The ``.tox/`` directory contains both virtual environments and log files. For most projects, caching the entire
directory is the simplest approach. However, you can exclude specific subdirectories to reduce cache size:

**Cache (include)**:

- ``.tox/<env_name>/`` — virtual environments with installed packages
- ``.tox/.pkg/`` — built wheel cache (if using ``package = "wheel"``)

**Do not cache (exclude)**:

- ``.tox/<env_name>/log/`` — log files from previous runs (not needed, grows over time)
- ``.tox/<env_name>/tmp/`` — temporary files

For GitHub Actions, use the ``path`` parameter with negation patterns:

.. code-block:: yaml

    - name: Cache tox environments
      uses: actions/cache@v4
      with:
        path: |
          .tox/
          !.tox/*/log/
          !.tox/*/tmp/
        key: tox-${{ runner.os }}-${{ matrix.python-version }}-${{ hashFiles('pyproject.toml') }}

.. _cicd-caching-uv:

Using uv for faster dependency resolution
=========================================

The :pypi:`tox-uv` plugin replaces pip with `uv <https://docs.astral.sh/uv/>`_ inside tox environments. This
dramatically speeds up dependency installation, often by an order of magnitude:

.. code-block:: bash

    uv tool install tox --with tox-uv

For even faster setups, enable uv's own caching in GitHub Actions:

.. code-block:: yaml

    - uses: astral-sh/setup-uv@v5
      with:
        enable-cache: true
        cache-dependency-glob: "pyproject.toml"

This caches uv's download cache (not the tox environments themselves), so uv skips re-downloading packages it
has already fetched.

.. _cicd-caching-strategy:

Cache invalidation strategy
===========================

| Choose your cache key granularity based on how frequently your dependencies change:

- **Stable dependencies** (infrequent updates): Include ``pyproject.toml`` or ``requirements.txt`` in the cache
  hash. Cache hits are common, and misses are cheap.

- **Active development** (frequent dependency changes): Use a coarser key based on branch name or week number so
  that partial cache hits trigger incremental reinstalls instead of full rebuilds:

  .. code-block:: yaml

      key: tox-${{ runner.os }}-${{ matrix.python-version }}-week-${{ github.run_number }}

- **Monorepo or multi-project**: Scope the cache per project directory:

  .. code-block:: yaml

      key: tox-${{ runner.os }}-${{ matrix.python-version }}-${{ hashFiles('packages/mylib/pyproject.toml') }}

.. ------------------------------------------------------------------------------------------

.. Coverage reporting

.. ------------------------------------------------------------------------------------------

.. _cicd-coverage:

******************************************
 Test coverage reporting with Codecov
******************************************

.. _cicd-coverage-tox-config:

tox configuration for coverage
==============================

Configure each test environment to generate coverage data, then use a dedicated ``coverage`` environment to
aggregate and report results:

.. tab:: TOML

    .. code-block:: toml

        requires = ["tox>=4"]
        env_list = ["3.13", "3.12", "3.11", "coverage"]

        [env_run_base]
        deps = ["pytest>=8", "pytest-cov>=5"]
        set_env.COVERAGE_FILE = "{work_dir}/.coverage.{env_name}"
        commands = [
            [
                "pytest",
                "--cov",
                "--cov-report=term-missing",
                "--cov-report=xml:{work_dir}/coverage.{env_name}.xml",
                "tests",
            ],
        ]

        [env.coverage]
        skip_install = true
        deps = ["coverage[toml]"]
        depends = ["3.*"]
        commands = [
            ["coverage", "combine"],
            ["coverage", "report", "--fail-under=80"],
            ["coverage", "xml", "-o", "coverage.xml"],
        ]

.. tab:: INI

    .. code-block:: ini

        [tox]
        requires = tox>=4
        env_list = 3.13, 3.12, 3.11, coverage

        [testenv]
        deps =
            pytest>=8
            pytest-cov>=5
        set_env =
            COVERAGE_FILE = {toxworkdir}/.coverage.{envname}
        commands =
            pytest --cov --cov-report=term-missing --cov-report=xml:{toxworkdir}/coverage.{envname}.xml tests

        [testenv:coverage]
        skip_install = true
        deps = coverage[toml]
        depends = 3.*
        commands =
            coverage combine
            coverage report --fail-under=80
            coverage xml -o coverage.xml

Key points in this configuration:

- ``set_env.COVERAGE_FILE`` ensures each environment writes coverage data to a unique file, preventing parallel
  runs from overwriting each other.
- ``--cov-report=xml:{work_dir}/coverage.{env_name}.xml`` generates per-environment XML reports that Codecov can
  ingest individually.
- The ``coverage`` environment uses :ref:`depends` to run only after all test environments (``3.*``) complete.
- ``coverage combine`` merges the per-environment data files before generating the final report.

.. _cicd-coverage-pyproject:

Coverage configuration in ``pyproject.toml``
=============================================

Configure coverage behavior in ``pyproject.toml`` for consistent results across local and CI runs:

.. code-block:: toml

    [tool.coverage.run]
    parallel = true
    source = ["src"]
    branch = true

    [tool.coverage.report]
    fail_under = 80
    show_missing = true
    exclude_lines = [
        "pragma: no cover",
        "if TYPE_CHECKING:",
        "if __name__ == .__main__.",
    ]

    [tool.coverage.paths]
    source = [
        "src",
        ".tox/*/lib/python*/site-packages",
        ".tox/*/Lib/site-packages",
    ]

The ``[tool.coverage.paths]`` section is critical for CI: it tells coverage to treat packages installed inside
``.tox/`` virtual environments as the same source as the local ``src/`` directory, so coverage data from different
environments merges correctly.

.. _cicd-coverage-codecov-upload:

Uploading coverage to Codecov
=============================

**GitHub Actions**: Upload per-environment XML reports using the Codecov action:

.. code-block:: yaml

    - name: Upload coverage to Codecov
      if: always()
      uses: codecov/codecov-action@v4
      with:
        files: coverage.3.10.xml,coverage.3.11.xml,coverage.3.12.xml,coverage.3.13.xml
        flags: unittests
        fail_ci_if_error: false
      env:
        CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}

.. note::

    Use ``if: always()`` so coverage uploads even when tests fail. This lets Codecov track coverage changes on
    branches where tests are expected to fail initially.

    For private repositories, add your Codecov token as a repository secret. Public repositories on GitHub can
    omit the token — Codecov auto-detects them.

**GitLab CI**: Upload the combined coverage XML as an artifact with a coverage report:

.. code-block:: yaml

    coverage:
      stage: coverage
      script:
        - tox run -e coverage
      artifacts:
        reports:
          coverage_report:
            coverage_format: cobertura
            path: coverage.xml
        expire_in: 1 week
      coverage: '/(?i)total.*? (100(?:\.0+)?\%|[1-9]?\d(?:\.\d+)?\%)$/'

.. _cicd-coverage-codecov-yaml:

Codecov configuration
=====================

Create a ``codecov.yml`` at the repository root to control how Codecov processes your coverage data:

.. code-block:: yaml

    # codecov.yml
    coverage:
      status:
        project:
          default:
            target: 80%
            threshold: 1%
        patch:
          default:
            target: 80%
            threshold: 5%

    comment:
      layout: "header, diff, flags, files"
      behavior: default
      require_changes: true

    flags:
      unittests:
        paths:
          - src/
        carryforward: true

The ``carryforward: true`` flag ensures that coverage data from previous uploads is used when a flag is not present
in the current upload (for example, when only one Python version runs in a PR check).

.. ------------------------------------------------------------------------------------------

.. Failure notifications

.. ------------------------------------------------------------------------------------------

.. _cicd-notifications:

******************************************
 Failure notifications
******************************************

.. _cicd-notifications-github-slack:

Slack notifications (GitHub Actions)
====================================

Use a dedicated notification job that runs after the test matrix:

.. code-block:: yaml

    jobs:
      test:
        # ... test job configuration ...

      notify:
        needs: test
        if: always() && needs.test.result == 'failure' && github.ref == 'refs/heads/main'
        runs-on: ubuntu-latest
        steps:
          - name: Notify Slack on failure
            uses: rtCamp/action-slack-notify@v2
            env:
              SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK }}
              SLACK_CHANNEL: "#ci-alerts"
              SLACK_COLOR: "danger"
              SLACK_TITLE: "CI failed on ${{ github.ref_name }}"
              SLACK_MESSAGE: |
                Commit `${{ github.sha }}` by ${{ github.actor }} failed.
                <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|View run details>

.. _cicd-notifications-github-comment:

Pull request comment on failure (GitHub Actions)
================================================

Post a comment on the pull request when CI fails:

.. code-block:: yaml

    jobs:
      test:
        # ... test job configuration ...

      notify-pr:
        needs: test
        if: failure() && github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        permissions:
          pull-requests: write
        steps:
          - uses: actions/github-script@v7
            with:
              script: |
                const runUrl = `${context.serverUrl}/${context.repo.owner}/${context.repo.repo}/actions/runs/${context.runId}`;
                await github.rest.issues.createComment({
                  owner: context.repo.owner,
                  repo: context.repo.repo,
                  issue_number: context.issue.number,
                  body: [
                    `## :x: CI Failed`,
                    ``,
                    `The test suite failed on this pull request.`,
                    ``,
                    `- **Commit**: \`${context.sha.substring(0, 7)}\``,
                    `- **Workflow**: [${context.workflow}](${runUrl})`,
                    ``,
                    `Please check the [action logs](${runUrl}) for details.`,
                  ].join('\n'),
                });

.. _cicd-notifications-gitlab:

GitLab CI failure notifications
===============================

GitLab CI has built-in notification support via ``when: on_failure``:

.. code-block:: yaml

    notify:
      stage: .post
      when: on_failure
      image: curlimages/curl:latest
      script:
        - |
          curl -X POST "$SLACK_WEBHOOK_URL" \
            -H 'Content-Type: application/json' \
            -d "{
              \"text\": \":x: Pipeline *$CI_PIPELINE_ID* failed on *$CI_COMMIT_REF_NAME*\n
              Commit: $CI_COMMIT_SHORT_SHA by $CI_COMMIT_AUTHOR\n
              <$CI_PIPELINE_URL|View pipeline>\"
            }"

For email notifications, use GitLab's built-in pipeline email integration under **Settings > Integrations >
Pipelines emails** rather than a custom job.

.. _cicd-notifications-conditional:

Conditional notifications
=========================

Avoid notification fatigue by limiting alerts to specific conditions:

.. code-block:: yaml

    notify:
      needs: test
      # Only notify on main branch failures, not PRs (PR authors see results in the GitHub UI)
      if: failure() && github.ref == 'refs/heads/main'
      runs-on: ubuntu-latest
      steps:
        # ... notification steps ...

You can also schedule periodic notifications for long-running test suites:

.. code-block:: yaml

    nightly-test:
      runs-on: ubuntu-latest
      if: github.event_name == 'schedule'
      steps:
        - uses: actions/checkout@v4
        # ... run tests ...
        - name: Send weekly summary
          if: always()
          uses: rtCamp/action-slack-notify@v2
          env:
            SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK }}
            SLACK_TITLE: "Nightly test report — ${{ job.status }}"

.. ------------------------------------------------------------------------------------------

.. Complete reference configurations

.. ------------------------------------------------------------------------------------------

.. _cicd-reference:

******************************************
 Complete reference configurations
******************************************

This section provides full, copy-paste-ready configurations that combine all the practices above.

.. _cicd-reference-project-toml:

Project configuration (``tox.toml``)
====================================

A complete tox 4.x configuration with coverage support:

.. code-block:: toml

    requires = ["tox>=4"]
    env_list = ["3.13", "3.12", "3.11", "3.10", "coverage", "lint", "type"]
    skip_missing_interpreters = true

    [env_run_base]
    description = "run tests under {base_python}"
    deps = ["pytest>=8", "pytest-cov>=5"]
    set_env.COVERAGE_FILE = "{work_dir}/.coverage.{env_name}"
    commands = [
        [
            "pytest",
            "--cov",
            "--cov-report=term-missing",
            "--cov-report=xml:{work_dir}/coverage.{env_name}.xml",
            "tests",
            { replace = "posargs", extend = true },
        ],
    ]

    [env.coverage]
    description = "aggregate coverage from all test environments"
    skip_install = true
    deps = ["coverage[toml]"]
    depends = ["3.*"]
    commands = [
        ["coverage", "combine"],
        ["coverage", "report", "--fail-under=80"],
        ["coverage", "xml", "-o", "coverage.xml"],
        ["coverage", "html", "-d", "{work_dir}/htmlcov"],
    ]

    [env.lint]
    description = "run linters"
    skip_install = true
    deps = ["ruff"]
    commands = [
        ["ruff", "check", "."],
        ["ruff", "format", "--check", "."],
    ]

    [env.type]
    description = "run type checking"
    deps = ["mypy"]
    commands = [["mypy", "src"]]

    [gh.python]
    "3.13" = ["3.13", "lint", "type"]
    "3.12" = ["3.12"]
    "3.11" = ["3.11"]
    "3.10" = ["3.10"]

.. _cicd-reference-github:

GitHub Actions workflow
=======================

A complete GitHub Actions workflow that corresponds to the tox configuration above:

.. code-block:: yaml

    # .github/workflows/tests.yml
    name: tests
    on:
      push:
        branches: [main]
      pull_request:

    permissions:
      contents: read

    env:
      FORCE_COLOR: 1

    concurrency:
      group: tests-${{ github.ref }}
      cancel-in-progress: true

    jobs:
      test:
        name: test (${{ matrix.python-version }}, ${{ matrix.os }})
        runs-on: ${{ matrix.os }}
        strategy:
          fail-fast: false
          matrix:
            os: [ubuntu-latest]
            python-version: ["3.10", "3.11", "3.12", "3.13"]
            include:
              - os: windows-latest
                python-version: "3.13"
              - os: macos-latest
                python-version: "3.13"
        steps:
          - uses: actions/checkout@v4

          - name: Set up Python ${{ matrix.python-version }}
            uses: actions/setup-python@v5
            with:
              python-version: ${{ matrix.python-version }}

          - name: Install uv
            uses: astral-sh/setup-uv@v5
            with:
              enable-cache: true
              cache-dependency-glob: "pyproject.toml"

          - name: Install tox
            run: uv tool install tox --with tox-gh --with tox-uv

          - name: Cache tox environments
            uses: actions/cache@v4
            with:
              path: .tox
              key: tox-${{ runner.os }}-${{ matrix.python-version }}-${{ hashFiles('pyproject.toml', 'tox.toml') }}
              restore-keys: |
                tox-${{ runner.os }}-${{ matrix.python-version }}-

          - name: Run tox
            run: tox run

          - name: Upload coverage
            if: always() && runner.os == 'Linux'
            uses: codecov/codecov-action@v4
            with:
              files: .tox/coverage.${{ matrix.python-version }}.xml
              flags: unittests-${{ matrix.python-version }}
              fail_ci_if_error: false
            env:
              CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}

      coverage:
        needs: test
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - uses: actions/setup-python@v5
            with:
              python-version: "3.13"
          - uses: astral-sh/setup-uv@v5
          - run: uv tool install tox --with tox-uv
          - name: Download coverage data from all test jobs
            uses: actions/download-artifact@v4
            with:
              pattern: coverage-*
              path: .tox/
              merge-multiple: true
            continue-on-error: true
          - run: tox run -e coverage

      notify:
        needs: [test, coverage]
        if: failure() && github.ref == 'refs/heads/main'
        runs-on: ubuntu-latest
        steps:
          - name: Notify Slack
            uses: rtCamp/action-slack-notify@v2
            env:
              SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK }}
              SLACK_CHANNEL: "#ci-alerts"
              SLACK_COLOR: "danger"
              SLACK_TITLE: "CI failed on ${{ github.ref_name }}"
              SLACK_MESSAGE: |
                Commit `${{ github.sha }}` by ${{ github.actor }} failed.
                <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|View run>

.. _cicd-reference-gitlab:

GitLab CI configuration
=======================

A complete ``.gitlab-ci.yml`` for the same project:

.. code-block:: yaml

    # .gitlab-ci.yml
    default:
      image: python:3.13

    variables:
      FORCE_COLOR: "1"

    stages:
      - test
      - coverage
      - notify

    .test-template:
      stage: test
      before_script:
        - curl -LsSf https://astral.sh/uv/install.sh | sh
        - export PATH="$HOME/.local/bin:$PATH"
        - uv tool install tox --with tox-uv
      script:
        - tox run -e $PYTHON_VERSION
      cache:
        key: "tox-$PYTHON_VERSION-${CI_COMMIT_REF_SLUG}"
        paths:
          - .tox/
      artifacts:
        paths:
          - .tox/coverage.*.xml
        expire_in: 1 day
        when: always

    test-3.10:
      extends: .test-template
      image: python:3.10
      variables:
        PYTHON_VERSION: "3.10"

    test-3.11:
      extends: .test-template
      image: python:3.11
      variables:
        PYTHON_VERSION: "3.11"

    test-3.12:
      extends: .test-template
      image: python:3.12
      variables:
        PYTHON_VERSION: "3.12"

    test-3.13:
      extends: .test-template
      image: python:3.13
      variables:
        PYTHON_VERSION: "3.13"

    coverage:
      stage: coverage
      image: python:3.13
      needs:
        - test-3.10
        - test-3.11
        - test-3.12
        - test-3.13
      before_script:
        - curl -LsSf https://astral.sh/uv/install.sh | sh
        - export PATH="$HOME/.local/bin:$PATH"
        - uv tool install tox --with tox-uv
      script:
        - tox run -e coverage
      artifacts:
        reports:
          coverage_report:
            coverage_format: cobertura
            path: coverage.xml
        expire_in: 1 week
      coverage: '/(?i)total.*? (100(?:\.0+)?\%|[1-9]?\d(?:\.\d+)?\%)$/'

    notify:
      stage: notify
      when: on_failure
      image: curlimages/curl:latest
      script:
        - |
          curl -X POST "$SLACK_WEBHOOK_URL" \
            -H 'Content-Type: application/json' \
            -d "{
              \"text\": \":x: Pipeline *$CI_PIPELINE_ID* failed on *$CI_COMMIT_REF_NAME*\n
              Commit: $CI_COMMIT_SHORT_SHA by $CI_COMMIT_AUTHOR\n
              <$CI_PIPELINE_URL|View pipeline>\"
            }"
