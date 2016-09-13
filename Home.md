![Alt text](http://g.gravizo.com/g?
digraph G {
        rankdir="LR";
        bgcolor="transparent";
        /* 
         * Define the forks
         */
        JB[shape=plaintext, label="Jeckyll-bootstrap"];
        JBTheme[shape=plaintext, label="JB-Theme"];
        JB4S[shape=plaintext, label="Jeckyll-bootstrap-4-scholars"];
        JBTheme-i2cvb[shape=plaintext, label="JB-I2Cvb-Theme"];
        JB -> JB4S [style=dashed, label=fork];
        JBTheme -> JBTheme-i2cvb [style=dashed, label=fork];
        /*
         * use comments to let the graph code breath
         */
        node[width=0.15, height=0.15, shape=point];
        edge[weight=2, arrowhead=none];
        node[group=main];
        1 -> 2 -> 3 -> 4 -> 5;
        node[group=branch];
        2 -> 6;
        6 -> 10[style=dashed,label="+3"];
        10 -> 4;
}
)
