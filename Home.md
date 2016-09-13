![Alt text](http://g.gravizo.com/g?
digraph G {
        /* use comments to let the graph code breath
         */
        rankdir="LR";
        bgcolor="transparent";
        /* 
         *         Define Repos
         */
        node[shape=plaintext];
        JB             [label="Jeckyll-bootstrap"];
        JBTheme        [label="JB-Theme"];
        JB4S           [label="Jeckyll-bootstrap-4-scholars"];
        JBThemeI2cvb   [label="JB-I2Cvb-Theme"];
        I2CvbMain      [label="I2Cvb.github.io"];
        /* 
         *         Indicate forks
         */
        edge[style=dasehed, label=fork];
        JB -> JB4S;
        JBTheme -> JBThemeI2cvb;
        /* 
         *        Branches
         */
        node[shape=box];
        JB_master            [label="master"];
        JBTheme_master       [label="master"];
        JB4S_master          [label="master"];
        JB4S_fork          [label="fork"];
        JB4S_ghpage          [label="gh-page"];
        JBThemeI2cvb_master  [label="master"];
        JBThemeI2cvb_ghpage  [label="gh-page"];
        I2CvbMain_master     [label="master"];
        I2CvbMain_xx     [label="xx"];
        I2CvbMain_yy     [label="yy"];
        I2CvbMain_zz     [label="zz"];
        I2CvbMain_kk     [label="kk"];
        /* 
         *        Other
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
