![Alt text](http://g.gravizo.com/g?
  digraph G {
    rankdir="LR";
    bgcolor="transparent";
    node[width=0.15,height=0.15,shape=point];
    edge[weight=2,arrowhead=none];

    subgraph cluster0 {
      node [style=filled,color=white];
      style=filled;
      color=lightgrey;
      a0 -> a1 -> a2 -> a3;
      label = "process #1";
    }

    subgraph cluster1 {
      node [style=filled];
      b0 -> b1 -> b2 -> b3;
      label = "process #2";
      color=blue
    }
    
    node[group=main];
    1 -> 2 -> 3 -> 4 -> 5 -> start;
    node[group=branch];
    2 -> 6;
    6 -> 10[style=dashed,label="+3"];
    10 -> 4;

    start -> a0;
    start -> b0;
    a1 -> b3;
    b2 -> a3;
    a3 -> a0;
    a3 -> end;
    b3 -> end;

    start [shape=Mdiamond];
    end [shape=Msquare];
  }
)
