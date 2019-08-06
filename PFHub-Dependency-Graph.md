# PFHub Dependency Graph

This is the full dependency graph for PFHub generated using Nix. The command used to generate is

    $ nix-store -q --graph \
      $(nix-store --realise \
      /nix/store/bhlckaq06arbwij8i45wr7i96qz5yhss-user-environment.drv) \
      | sed '2 i\ratio=1;margin=0;' \
      | dot -T svg -o out.svg

It's best viewed by downloading and viewing rather than in the browser. The bottom of the graph has the PFHub user environment. Working further up in the graph moves deeper into the dependency tree. The graph is an SVG so will no lose resolution on zooming.

[[dependencies.svg|Dependency Graph]]
