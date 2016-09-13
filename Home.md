![Alt text](http://g.gravizo.com/g?
digraph G {
        /* use comments to let the graph code breath
         */
        rankdir="LR";
        bgcolor="transparent";
        /* 
         *         Define Repos
         */
        JB[shape=plaintext, label="Jeckyll-bootstrap"];
        JBTheme[shape=plaintext, label="JB-Theme"];
        JB4S[shape=plaintext, label="Jeckyll-bootstrap-4-scholars"];
        JBThemeI2cvb[shape=plaintext, label="JB-I2Cvb-Theme"];
        I2CvbMain[shape=plaintext, label="I2Cvb.github.io"];
        /* 
         *         Indicate forks
         */
        JB -> JB4S [style=dashed, label=fork];
        JBTheme -> JBThemeI2cvb [style=dashed, label=fork];
        /* 
         *         Other
         */
        node[shape=plaintext];
        AAA;
        BBB;
        CCC;
        node[width=0.15, height=0.15, shape=point];
        edge[weight=2, arrowhead=none];
        node[group=main];
        AAA -> 2 -> 3 -> 4 -> 5;
        node[group=branch];
        2 -> 6;
        6 -> 10[style=dashed,label="+3"];
        10 -> 4;
        node[group=xx];
        I2CvbMain -> BBB;
}
)
