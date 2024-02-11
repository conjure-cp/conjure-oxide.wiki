* This document lists common patterns and issues we've had in our Github actions, and practical solutions to them. 
* The first point of reference should be the official documentation, but if that is ever unclear, here would be a good place to look!

Terminology used in this document: 
 * A *workflow* contains multiple independently ran *tasks*. Each task runs a series of *steps*. Steps can call predefined *actions*, or run shell commands.

<details>
<summary><h3>I want to have a step output multilined / complex text</h3></summary>

```yml
- name: Calculate PR doc coverage
  id: prddoc
  run: |
    RUSTDOCFLAGS='-Z unstable-options --show-coverage' cargo +nightly doc --workspace --no-deps > coverage.md
    echo 'coverage<<EOFABC' >> $GITHUB_OUTPUT
    echo "$(cat coverage.md)" >> $GITHUB_OUTPUT
    echo 'EOFABC' >> $GITHUB_OUTPUT```
```

The entire output of `cargo doc` can be substituted into later jobs by using `${{ steps.prdoc.outputs.coverage }}`
</details> 
<details>
<summary><h3>workflow_run: I want a workflow that runs for a PR and can write to the repo</h3></summary>

PR branches and their workflows typically live in on a branch on an external fork. Therefore, they cannot write to the repository. The solution is to split things into two workflows - one that runs on the PR with read-only permissions, and one that runs on main and can write to the repository.

This is called a `workflow_run` workflow. Read [the docs](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#workflow_run).
</details> 
<details>
<summary><h3>I want to access the calling PR in a workflow_run workflow</h3></summary>

`workflow_run` jobs do not get access to the calling workflows details by default. We can use the api to get this:

```yml
      - name: Get pr info
        id: prinfo
        uses: actions/github-script@v6
        with:
          script: |
            const {data: callee_run } = await github.rest.actions.getWorkflowRun({
               owner: context.repo.owner,
               repo: context.repo.repo,
               run_id: context.payload.workflow_run.id,
            });
            console.log(callee_run.pull_requests[0]);
            return callee_run.pull_requests[0];

      - name: Get pr repo
        id: prrepo
        uses: actions/github-script@v6
        with:
          result-encoding: string
               repo: context.repo.repo,
               run_id: context.payload.workflow_run.id,
            });
            return callee_run.repository.full_name;
```

* `prinfo` outputs as JSON, but stringified. To use it as an object, do something like `${{fromJson(steps.prinfo.outputs.result).head.sha}}`.
* `prrepo` outputs a string not an object, so requires `result-encoding:string`. Otherwise, the result returned is the json representation of the string (`"repo_name"`) instead of the contents of the string (`repo_name`).

**This is required for getting sha's / checking out commits - the `github.sha` of a `workflow_run` workflow is the head of main.**

</details>
<details>
<summary><h3>How do I get x commit inside a PR workflow? What do all the different github sha's mean?</h3></summary>

**If you are running in a workflow_run workflow, you will need to get the calling PR first. See [I want to access the calling PR in a workflow_run workflow](https://github.com/conjure-cp/conjure-oxide/wiki/_new#i-want-to-access-the-calling-pr-in-a-workflow_run-workflow) instead.**


The default `github.sha` is a temporary commit representing the state of the repo should the PR be merged now. You probably want `github.event.pull_request.head.sha`. Read [The many SHAs of a github pull request](https://www.kenmuse.com/blog/the-many-shas-of-a-github-pull-request/).


</details>



