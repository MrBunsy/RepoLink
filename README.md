RepoLink
========

Plugin to enable "live" linking of objects across repositories.

Config in `cfg/cfg.d/` will need copying into archive and modifying, for both master and satelite repositories.

Adds metadata (`repo_link`) to the eprint object on master repository.

If `<div class="repo_links"></div>` is added to the citation on the satelite repository then it will run javascript to look up (via `get_repo_links`) the master repository eprints and show a list of related eprints.

`make_ingredient.sh` can be run to turn a checkout of this repo into an eprints ingredient.