# Temporäre Seite zum gemeinsamen Entwickeln
**wird später (wenn fertig) in die config-Seiten verlegt**

Start mit der Hamburger config (http://wiki.freifunk.net/Freifunk_Hamburg/Gateway#bird6_routing_daemon) und langsames Anpassen an unsere Situation

## bird IPv4:

    define wi_addr_ic = 10.207.0.56;  # lotuswurzel = wiesbaden1
    define mz_addr_ic = 10.207.11.37;  # lotuswurzel = mainz11
    define wi_addr_wi = 10.56.0.23;
    define mz_addr_mz = 10.37.0.23;
    #define wi_router_id = 10.207.0.56;
    #define mz_router_id = mz_addr_ic;
    router id 10.207.0.56;  # dummy
    
    table ic_wi; # BGP Peerings 4 wi (ICVPN)
    table ic_mz; # BGP Peerings 4 mz (ICVPN)
    table kern_wimz;
    table bla;
    
    function is_freifunk_dn42() {
        return (net ~ [
            10.0.0.0/8{12,32},
            172.22.0.0/15+,
            172.31.0.0/16
            ]);
    }
    
    function is_wimz_self_nets() {
        return (net ~ [10.56.0.0/16+,
                       10.37.0.0/16+]);
    }
    
    function is_wi_self_net() {
        return (net ~ [10.56.0.0/16+]);
    }
    
    function is_mz_self_net() {
        return (net ~ [10.37.0.0/16+]);
    }
    
    # TEST
    protocol device {
        scan time 30;
        table bla;
    };
    # import only self from kernel, export anything but wi&mz
    protocol kernel kern_import {
        scan time 30;
        import where is_wimz_self_nets();
        export none;
        table kern_wimz;
        kernel table 254;   # main
    };
    protocol pipe pipe_imp_wi {
        import where is_wi_self_net();
        export none;
        table ic_wi;
        peer table kern_wimz;
    };
    protocol pipe pipe_imp_mz from pipe_imp_wi {
        import where is_mz_self_net();
        table ic_mz;
    };
    
    protocol kernel kernel_wi {
        scan time 30;
        import none;    #where is_wi_self_net();
        export filter {
            if is_wimz_self_nets() then
                reject;
            krt_prefsrc = wi_addr_wi;
            accept;
        };
        table ic_wi;
        kernel table 56;
    };
    
    protocol kernel kernel_mz {
        scan time 30;
        import none;     #where is_mz_self_net();
        export filter {
            if is_wimz_self_nets() then
                reject;
            krt_prefsrc = mz_addr_mz;
            accept;
        };
        table ic_mz;
        kernel table 37;
    };
    
    # templates for iBGP
    template bgp bgp_ibgp_wi {
        local wi_addr_wi as 65036;
        router id 10.207.0.56;
        table ic_wi;
        import all;  # EXPERIMENT !!!!!
        export where source = RTS_BGP;
        direct;
        gateway direct;
    };
    
    template bgp bgp_ibgp_mz from bgp_ibgp_wi {
        local mz_addr_mz as 65037;
        router id 10.207.11.37;
        table ic_mz;
    };
    
    # templates for eBGP
    template bgp bgp_ic_wi {
        local wi_addr_ic as 65036;
        router id 10.207.0.56;
        table ic_wi;
        import where (is_freifunk_dn42() && !is_wimz_self_nets());
        export where (is_wi_self_net() || (source = RTS_BGP));  # oder nur eigene???
        direct;
    };
    
    template bgp bgp_ic_mz from bgp_ic_wi {
        local mz_addr_ic as 65037;
        router id 10.207.11.37;
        table ic_mz;
        export where (is_mz_self_net() || (source = RTS_BGP));  # oder nur eigene???
    };
    
    # P E E R I N G S
    # iBGP 
    
    #protocol bgp wiesbaden11 from bgp_ibgp_wi { # hinterschinken = wiesbaden11
    #    neighbor 10.56.0.5 as 65036;
    #};
    
    #protocol bgp wiesbaden12 from bgp_ibgp_wi { # spinat = wiesbaden12
    #    neighbor 10.56.0.7 as 65036;
    #};
    
    #protocol bgp mainz1 from bgp_ibgp_mz { # hinterschinken = mainz1
    #    neighbor 10.37.0.5 as 65037;
    #};
    
    #protocol bgp mainz2 from bgp_ibgp_mz { # spinat = mainz2
    #    neighbor 10.37.0.7 as 65037;
    #};
    
    # P E E R I N G S
    # eBGP (siehe IPv6)
    
    protocol bgp Augsburg1_wi from bgp_ic_wi {
        neighbor 10.207.0.17 as 65050;
    };
    protocol bgp Augsburg1_mz from bgp_ic_mz {
        neighbor 10.207.0.17 as 65050;
    };
    
    protocol bgp Augsburg2_wi from bgp_ic_wi {
        neighbor 10.207.0.68 as 65050;
    };
    protocol bgp Augsburg2_mz from bgp_ic_mz {
        neighbor 10.207.0.68 as 65050;
    };
    
    protocol bgp BadZwischenahn1_wi from bgp_ic_wi {
        neighbor 10.207.0.26 as 65025;
    };
    protocol bgp BadZwischenahn1_mz from bgp_ic_mz {
        neighbor 10.207.0.26 as 65025;
    };
    
    protocol bgp basel1_wi from bgp_ic_wi {
        neighbor 10.207.5.1 as 65090;
    };
    protocol bgp basel1_mz from bgp_ic_mz {
        neighbor 10.207.5.1 as 65090;
    };
    
    #protocol bgp Bayreuth1_wi from bgp_ic_wi {
    #    neighbor 10.207.0.28 as 65025;
    #};
    #protocol bgp Bayreuth1_mz from bgp_ic_mz {
    #    neighbor 10.207.0.28 as 65025;
    #};
    
    protocol bgp Berlin1_wi from bgp_ic_wi {
        neighbor 10.207.0.5 as 44194;
    };
    protocol bgp Berlin1_mz from bgp_ic_mz {
        neighbor 10.207.0.5 as 44194;
    };
    
    protocol bgp Bielefeld1_wi from bgp_ic_wi {
        neighbor 10.207.0.59 as 65529;
    };
    protocol bgp Bielefeld1_mz from bgp_ic_mz {
        neighbor 10.207.0.59 as 65529;
    };
    
    protocol bgp Bielefeld2_wi from bgp_ic_wi {
        neighbor 10.207.0.67 as 65529;
    };
    protocol bgp Bielefeld2_mz from bgp_ic_mz {
        neighbor 10.207.0.67 as 65529;
    };
    
    protocol bgp braunschweig1_wi from bgp_ic_wi {
        neighbor 10.207.0.40 as 65380;
    };
    protocol bgp braunschweig1_mz from bgp_ic_mz {
        neighbor 10.207.0.40 as 65380;
    };
    
    protocol bgp braunschweig2_wi from bgp_ic_wi {
        neighbor 10.207.0.41 as 65380;
    };
    protocol bgp braunschweig2_mz from bgp_ic_mz {
        neighbor 10.207.0.41 as 65380;
    };
    
    protocol bgp Bremen2_wi from bgp_ic_wi {
        neighbor 10.207.0.196 as 65196;
    };
    protocol bgp Bremen2_mz from bgp_ic_mz {
        neighbor 10.207.0.196 as 65196;
    };
    
    protocol bgp Chemnitz1_wi from bgp_ic_wi {
        neighbor 10.207.0.36 as 65053;
    };
    protocol bgp Chemnitz1_mz from bgp_ic_mz {
        neighbor 10.207.0.36 as 65053;
    };
    
    protocol bgp darmstadt1_wi from bgp_ic_wi {
        neighbor 10.207.0.218 as 65038;
    };
    protocol bgp darmstadt1_mz from bgp_ic_mz {
        neighbor 10.207.0.218 as 65038;
    };
    
    protocol bgp darmstadt2_wi from bgp_ic_wi {
        neighbor 10.207.0.219 as 65038;
    };
    protocol bgp darmstadt2_mz from bgp_ic_mz {
        neighbor 10.207.0.219 as 65038;
    };
    
    protocol bgp dreilaendereck1_wi from bgp_ic_wi {
        neighbor 10.207.0.75 as 65043;
    };
    protocol bgp dreilaendereck1_mz from bgp_ic_mz {
        neighbor 10.207.0.75 as 65043;
    };
    
    protocol bgp Dresden1_wi from bgp_ic_wi {
        neighbor 10.207.0.19 as 65051;
    };
    protocol bgp Dresden1_mz from bgp_ic_mz {
        neighbor 10.207.0.19 as 65051;
    };
    
    protocol bgp Dresden2_wi from bgp_ic_wi {
        neighbor 10.207.0.20 as 65051;
    };
    protocol bgp Dresden2_mz from bgp_ic_mz {
        neighbor 10.207.0.20 as 65051;
    };
    
    protocol bgp flensburg1_wi from bgp_ic_wi {
        neighbor 10.207.0.129 as 65056;
    };
    protocol bgp flensburg1_mz from bgp_ic_mz {
        neighbor 10.207.0.129 as 65056;
    };
    
    protocol bgp flensburg2_wi from bgp_ic_wi {
        neighbor 10.207.0.128 as 65056;
    };
    protocol bgp flensburg2_mz from bgp_ic_mz {
        neighbor 10.207.0.128 as 65056;
    };
    
    protocol bgp Franken1_wi from bgp_ic_wi {
        neighbor 10.207.0.23 as 65024;
    };
    protocol bgp Franken1_mz from bgp_ic_mz {
        neighbor 10.207.0.23 as 65024;
    };
    
    protocol bgp Franken2_wi from bgp_ic_wi {
        neighbor 10.207.0.24 as 65024;
    };
    protocol bgp Franken2_mz from bgp_ic_mz {
        neighbor 10.207.0.24 as 65024;
    };
    
    protocol bgp Franken3_wi from bgp_ic_wi {
        neighbor 10.207.0.31 as 65024;
    };
    protocol bgp Franken3_mz from bgp_ic_mz {
        neighbor 10.207.0.31 as 65024;
    };
    
    protocol bgp Frankfurt1_wi from bgp_ic_wi {
        neighbor 10.207.0.35 as 65026;
    };
    protocol bgp Frankfurt1_mz from bgp_ic_mz {
        neighbor 10.207.0.35 as 65026;
    };
    
    protocol bgp Freiburg1_wi from bgp_ic_wi {
        neighbor 10.207.0.21 as 65060;
    };
    protocol bgp Freiburg1_mz from bgp_ic_mz {
        neighbor 10.207.0.21 as 65060;
    };
    
    protocol bgp graz1_wi from bgp_ic_wi {
        neighbor 10.207.1.2 as 65048;
    };
    protocol bgp graz1_mz from bgp_ic_mz {
        neighbor 10.207.1.2 as 65048;
    };
    
    protocol bgp graz2_wi from bgp_ic_wi {
        neighbor 10.207.1.3 as 65048;
    };
    protocol bgp graz2_mz from bgp_ic_mz {
        neighbor 10.207.1.3 as 65048;
    };
    
    protocol bgp Gronau1_wi from bgp_ic_wi {
        neighbor 10.207.0.55 as 65526;
    };
    protocol bgp Gronau1_mz from bgp_ic_mz {
        neighbor 10.207.0.55 as 65526;
    };
    
    protocol bgp Gronau2_wi from bgp_ic_wi {
        neighbor 10.207.0.60 as 65526;
    };
    protocol bgp Gronau2_mz from bgp_ic_mz {
        neighbor 10.207.0.60 as 65526;
    };
    
    #protocol bgp Grossdraxdorf_wi from bgp_ic_wi {
    #    neighbor 10.207.0.25 as 65025;
    #};
    #protocol bgp Grossdraxdorf_mz from bgp_ic_mz {
    #    neighbor 10.207.0.25 as 65025;
    #};
    
    protocol bgp guetersloh1_wi from bgp_ic_wi {
        neighbor 10.207.0.132 as 65533;
    };
    protocol bgp guetersloh1_mz from bgp_ic_mz {
        neighbor 10.207.0.132 as 65533;
    };
    
    protocol bgp guetersloh2_wi from bgp_ic_wi {
        neighbor 10.207.0.133 as 65533;
    };
    protocol bgp guetersloh2_mz from bgp_ic_mz {
        neighbor 10.207.0.133 as 65533;
    };
    
    protocol bgp guetersloh3_wi from bgp_ic_wi {
        neighbor 10.207.0.134 as 65533;
    };
    protocol bgp guetersloh3_mz from bgp_ic_mz {
        neighbor 10.207.0.134 as 65533;
    };
    
    protocol bgp Halle1_wi from bgp_ic_wi {
        neighbor 10.207.0.13 as 65046;
    };
    protocol bgp Halle1_mz from bgp_ic_mz {
        neighbor 10.207.0.13 as 65046;
    };
    
    protocol bgp Halle2_wi from bgp_ic_wi {
        neighbor 10.207.0.14 as 65046;
    };
    protocol bgp Halle2_mz from bgp_ic_mz {
        neighbor 10.207.0.14 as 65046;
    };
    
    protocol bgp hamburg01_wi from bgp_ic_wi {
        neighbor 10.207.0.62 as 65112;
    };
    protocol bgp hamburg01_mz from bgp_ic_mz {
        neighbor 10.207.0.62 as 65112;
    };
    
    protocol bgp hamburg05_wi from bgp_ic_wi {
        neighbor 10.207.0.65 as 65112;
    };
    protocol bgp hamburg05_mz from bgp_ic_mz {
        neighbor 10.207.0.65 as 65112;
    };
    
    protocol bgp Hannover1_wi from bgp_ic_wi {
        neighbor 10.207.0.22 as 65511;
    };
    protocol bgp Hannover1_mz from bgp_ic_mz {
        neighbor 10.207.0.22 as 65511;
    };
    
    protocol bgp Jena1_wi from bgp_ic_wi {
        neighbor 10.207.0.33 as 65055;
    };
    protocol bgp Jena1_mz from bgp_ic_mz {
        neighbor 10.207.0.33 as 65055;
    };
    
    protocol bgp Jena2_wi from bgp_ic_wi {
        neighbor 10.207.0.66 as 65055;
    };
    protocol bgp Jena2_mz from bgp_ic_mz {
        neighbor 10.207.0.66 as 65055;
    };
    
    protocol bgp kbu_wi from bgp_ic_wi {
        neighbor 10.207.0.57 as 65528;
    };
    protocol bgp kbu_mz from bgp_ic_mz {
        neighbor 10.207.0.57 as 65528;
    };
    
    protocol bgp Koblenz_wi from bgp_ic_wi {
        neighbor 10.207.0.32 as 65032;
    };
    protocol bgp Koblenz_mz from bgp_ic_mz {
        neighbor 10.207.0.32 as 65032;
    };
    
    protocol bgp Leipzig1_wi from bgp_ic_wi {
        neighbor 10.207.0.1 as 65041;
    };
    protocol bgp Leipzig1_mz from bgp_ic_mz {
        neighbor 10.207.0.1 as 65041;
    };
    
    protocol bgp Leipzig2_wi from bgp_ic_wi {
        neighbor 10.207.0.2 as 65041;
    };
    protocol bgp Leipzig2_mz from bgp_ic_mz {
        neighbor 10.207.0.2 as 65041;
    };
    
    protocol bgp Ljubljana1_wi from bgp_ic_wi {
        neighbor 10.207.3.23 as 65023;
    };
    protocol bgp Ljubljana1_mz from bgp_ic_mz {
        neighbor 10.207.3.23 as 65023;
    };
    
    protocol bgp Ljubljana2_wi from bgp_ic_wi {
        neighbor 10.207.3.30 as 65023;
    };
    protocol bgp Ljubljana2_mz from bgp_ic_mz {
        neighbor 10.207.3.30 as 65023;
    };
    
    protocol bgp Luebeck1_wi from bgp_ic_wi {
        neighbor 10.207.0.130 as 65052;
    };
    protocol bgp Luebeck1_mz from bgp_ic_mz {
        neighbor 10.207.0.130 as 65052;
    };
    
    protocol bgp Luebeck2_wi from bgp_ic_wi {
        neighbor 10.207.0.131 as 65052;
    };
    protocol bgp Luebeck2_mz from bgp_ic_mz {
        neighbor 10.207.0.131 as 65052;
    };
    
    protocol bgp luenen_wi from bgp_ic_wi {
        neighbor 10.207.0.34 as 65034;
    };
    protocol bgp luenen_mz from bgp_ic_mz {
        neighbor 10.207.0.34 as 65034;
    };
    
    protocol bgp magdeburg1_wi from bgp_ic_wi {
        neighbor 10.207.39.1 as 65039;
    };
    protocol bgp magdeburg1_mz from bgp_ic_mz {
        neighbor 10.207.39.1 as 65039;
    };
    
    protocol bgp magdeburg2_wi from bgp_ic_wi {
        neighbor 10.207.39.2 as 65039;
    };
    protocol bgp magdeburg2_mz from bgp_ic_mz {
        neighbor 10.207.39.2 as 65039;
    };
    
    #protocol bgp moehne1_wi from bgp_ic_wi {
    #    neighbor 10.207.0.120 as 65057;
    #};
    #protocol bgp moehne1_mz from bgp_ic_mz {
    #    neighbor 10.207.0.120 as 65057;
    #};
    
    protocol bgp muenchen1_wi from bgp_ic_wi {
        neighbor 10.207.0.80 as 65080;
    };
    protocol bgp muenchen1_mz from bgp_ic_mz {
        neighbor 10.207.0.80 as 65080;
    };
    
    protocol bgp Oldenburg1_wi from bgp_ic_wi {
        neighbor 10.207.0.27 as 65513;
    };
    protocol bgp Oldenburg1_mz from bgp_ic_mz {
        neighbor 10.207.0.27 as 65513;
    };
    
    protocol bgp Oldenburg2_wi from bgp_ic_wi {
        neighbor 10.207.0.38 as 65513;
    };
    protocol bgp Oldenburg2_mz from bgp_ic_mz {
        neighbor 10.207.0.38 as 65513;
    };
    
    protocol bgp ostholstein1_wi from bgp_ic_wi {
        neighbor 10.207.0.135 as 65152;
    };
    protocol bgp ostholstein1_mz from bgp_ic_mz {
        neighbor 10.207.0.135 as 65152;
    };
    
    protocol bgp rheinland0_wi from bgp_ic_wi {
        neighbor 10.207.0.76 as 65078;
    };
    protocol bgp rheinland0_mz from bgp_ic_mz {
        neighbor 10.207.0.76 as 65078;
    };
    
    protocol bgp rheinland1_wi from bgp_ic_wi {
        neighbor 10.207.0.77 as 65078;
    };
    protocol bgp rheinland1_mz from bgp_ic_mz {
        neighbor 10.207.0.77 as 65078;
    };
    
    protocol bgp rheinland2_wi from bgp_ic_wi {
        neighbor 10.207.0.78 as 65078;
    };
    protocol bgp rheinland2_mz from bgp_ic_mz {
        neighbor 10.207.0.78 as 65078;
    };
    
    protocol bgp RheinNeckar_wi from bgp_ic_wi {
        neighbor 10.207.0.142 as 76118;
    };
    protocol bgp RheinNeckar_mz from bgp_ic_mz {
        neighbor 10.207.0.142 as 76118;
    };
    
    protocol bgp ruhrgebiet1_wi from bgp_ic_wi {
        neighbor 10.207.0.79 as 65079;
    };
    protocol bgp ruhrgebiet1_mz from bgp_ic_mz {
        neighbor 10.207.0.79 as 65079;
    };
    
    #protocol bgp stuttgart_wi from bgp_ic_wi {
    #    neighbor 10.207.0.11 as 65045;
    #};
    #protocol bgp stuttgart_mz from bgp_ic_mz {
    #    neighbor 10.207.0.11 as 65045;
    #};
    
    protocol bgp Treuenbrietzen_wi from bgp_ic_wi {
        neighbor 10.207.0.18 as 65045;
    };
    protocol bgp Treuenbrietzen_mz from bgp_ic_mz {
        neighbor 10.207.0.18 as 65045;
    };
    
    protocol bgp Weimar1_wi from bgp_ic_wi {
        neighbor 10.207.0.3 as 65057;
    };
    protocol bgp Weimar1_mz from bgp_ic_mz {
        neighbor 10.207.0.3 as 65057;
    };
    
    protocol bgp Weimar2_wi from bgp_ic_wi {
        neighbor 10.207.0.4 as 65057;
    };
    protocol bgp Weimar2_mz from bgp_ic_mz {
        neighbor 10.207.0.4 as 65057;
    };
    
    protocol bgp Wermelskirchen1_wi from bgp_ic_wi {
        neighbor 10.207.0.7 as 65530;
    };
    protocol bgp Wermelskirchen1_mz from bgp_ic_mz {
        neighbor 10.207.0.7 as 65530;
    };
    
    protocol bgp Wermelskirchen2_wi from bgp_ic_wi {
        neighbor 10.207.0.8 as 65530;
    };
    protocol bgp Wermelskirchen2_mz from bgp_ic_mz {
        neighbor 10.207.0.8 as 65530;
    };
    
    protocol bgp weststeiermark1_wi from bgp_ic_wi {
        neighbor 10.207.0.51 as 65054;
    };
    protocol bgp weststeiermark1_mz from bgp_ic_mz {
        neighbor 10.207.0.51 as 65054;
    };
    
    protocol bgp wuppertal1_wi from bgp_ic_wi {
        neighbor 10.207.0.73 as 65523;
    };
    protocol bgp wuppertal1_mz from bgp_ic_mz {
        neighbor 10.207.0.73 as 65523;
    };

## bird IPv6:

    define wi_addr_ic = fec0::a:cf:0:38;
    define mz_addr_ic = fec0::a:cf:b:25;
    define wi_addr_wi = fd56:b4dc:4b1e::a38:17;
    define mz_addr_mz = fd37:b4dc:4b1e::a25:17;
    #define wi_router_id = 10.207.0.56;   # lotuswurzel = wiesbaden1
    #define mz_router_id = 10.207.11.37;  # lotuswurzel = mainz11
    router id 10.207.0.56;  # dummy
    
    # routing tables
    table ic_wi; # BGP Peerings 4 wi (ICVPN)
    table ic_mz; # BGP Peerings 4 mz (ICVPN)
    
    # filter to check ulas
    function is_ula() {
     return (net ~ [ fc00::/7{48,64} ]);
    }
    
    function is_wimz_self_nets() {
        return (net ~ [fd56:b4dc:4b1e::/48+,
                       fd56:b4dc:4b1e::/48+]);
    }
    
    function is_wi_self_net() {
        return (net ~ [fd56:b4dc:4b1e::/48+]);
    }
    
    function is_mz_self_net() {
        return (net ~ [fd37:b4dc:4b1e::/48+]);
    }
    
    # import only self from kernel, export anything but wi&mz
    protocol kernel kernel_wi {
        scan time 30;
        import where is_wi_self_net();
        export filter {
            if is_wimz_self_nets() then
                reject;
            krt_prefsrc = wi_addr_wi;
            accept;
        };
        table ic_wi;
        kernel table 56;
    };
    
    protocol kernel kernel_mz {
        scan time 30;
        import where is_mz_self_net();
        export filter {
            if is_wimz_self_nets() then
                reject;
            krt_prefsrc = mz_addr_mz;
            accept;
        };
        table ic_mz;
        kernel table 37;
    };
    
    # templates for iBGP
    template bgp bgp_ibgp_wi {
        local wi_addr_wi as 65036;
        router id 10.207.0.56;
        table ic_wi;
        import all;  # EXPERIMENT !!!!!
        export where source = RTS_BGP;
        direct;
        gateway direct;
    };
    
    template bgp bgp_ibgp_mz from bgp_ibgp_wi {
        local mz_addr_mz as 65037;
        router id 10.207.11.37;
        table ic_mz;
    };
    
    # templates for eBGP
    template bgp bgp_ic_wi {
        local wi_addr_ic as 65036;
        router id 10.207.0.56;
        table ic_wi;
        import where (is_ula() && !is_wimz_self_nets());
        export where (is_wi_self_net() || (source = RTS_BGP));  # oder nur eigene???
        direct;
    };
    
    template bgp bgp_ic_mz from bgp_ic_wi {
        local mz_addr_ic as 65037;
        router id 10.207.11.37;
        table ic_mz;
        export where (is_mz_self_net() || (source = RTS_BGP));  # oder nur eigene???
    };
    
    # P E E R I N G S
    # #### iBGP #####
    
    #protocol bgp wiesbaden11 from bgp_ibgp_wi { # hinterschinken = wiesbaden11
    #    neighbor fd56:b4dc:4b1e::a38:5 as 65036;
    #};
    
    #protocol bgp wiesbaden12 from bgp_ibgp_wi { # spinat = wiesbaden12
    #    neighbor fd56:b4dc:4b1e::a38:7 as 65036;
    #};
    
    #protocol bgp mainz1 from bgp_ibgp_mz { # hinterschinken = mainz1
    #    neighbor fd37:b4dc:4b1e::a25:5 as 65037;
    #};
    
    #protocol bgp mainz2 from bgp_ibgp_mz { # spinat = mainz2
    #    neighbor fd37:b4dc:4b1e::a25:7 as 65037;
    #};
    
    # P E E R I N G S
    # #### eBGP #####
    
    protocol bgp Augsburg1_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:a as 65050;
    };
    protocol bgp Augsburg1_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:a as 65050;
    };
    
    protocol bgp Bayreuth_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:19 as 65025;
    };
    protocol bgp Bayreuth_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:19 as 65025;
    };
    
    protocol bgp Berlin1_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:5 as 44194;
    };
    protocol bgp Berlin1_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:5 as 44194;
    };
    
    protocol bgp Bielefeld1_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:59 as 65529;
    };
    protocol bgp Bielefeld1_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:59 as 65529;
    };
    
    protocol bgp Bielefeld2_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:60 as 65529;
    };
    protocol bgp Bielefeld2_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:60 as 65529;
    };
    
    protocol bgp Bremen2_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:c4 as 65196;
    };
    protocol bgp Bremen2_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:c4 as 65196;
    };
    
    protocol bgp Darmstadt1_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:218 as 65038;
    };
    protocol bgp Darmstadt1_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:218 as 65038;
    };
    
    protocol bgp Darmstadt2_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:219 as 65038;
    };
    protocol bgp Darmstadt2_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:219 as 65038;
    };
    
    protocol bgp diac24_wi from bgp_ic_wi {
        neighbor fec0::a:cf:ac:16 as 64600;
    };
    protocol bgp diac24_mz from bgp_ic_mz {
        neighbor fec0::a:cf:ac:16 as 64600;
    };
    
    protocol bgp Franken1_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:17 as 65024;
    };
    protocol bgp Franken1_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:17 as 65024;
    };
    
    protocol bgp Franken2_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:18 as 65024;
    };
    protocol bgp Franken2_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:18 as 65024;
    };
    
    #protocol bgp Freiburg1_wi from bgp_ic_wi {
    #    neighbor fec0::a:cf:0:21 as 65060;
    #};
    
    protocol bgp Gronau1_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:50 as 65526;
    };
    protocol bgp Gronau1_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:50 as 65526;
    };
    
    protocol bgp Gronau2_wi from bgp_ic_wi {
        neighbor fec0::a:cf:0:51 as 65526;
    };
    protocol bgp Gronau2_mz from bgp_ic_mz {
        neighbor fec0::a:cf:0:51 as 65526;
    };
    
    protocol bgp Kiel3_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:36 as 65525;
    };
    protocol bgp Kiel3_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:36 as 65525;
    };
    
    protocol bgp Ljubljana1_wi from bgp_ic_wi {
     neighbor fec0::a:cf:3:23 as 65023;
    };
    protocol bgp Ljubljana1_mz from bgp_ic_mz {
     neighbor fec0::a:cf:3:23 as 65023;
    };
    
    protocol bgp Ljubljana2_wi from bgp_ic_wi {
     neighbor fec0::a:cf:3:30 as 64768;
    };
    protocol bgp Ljubljana2_mz from bgp_ic_mz {
     neighbor fec0::a:cf:3:30 as 64768;
    };
    
    protocol bgp Luebeck1_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:82 as 65052;
    };
    protocol bgp Luebeck1_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:82 as 65052;
    };
    
    protocol bgp Luebeck2_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:83 as 65052;
    };
    protocol bgp Luebeck2_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:83 as 65052;
    };
    
    protocol bgp RheinNeckar_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:142 as 76118;
    };
    protocol bgp RheinNeckar_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:142 as 76118;
    };
    
    protocol bgp Weimar1_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:3 as 65042;
    };
    protocol bgp Weimar1_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:3 as 65042;
    };
    
    protocol bgp Wermelskirchen1_wi from bgp_ic_wi {
     neighbor fec0::a:cf:0:7 as 65530;
    };
    protocol bgp Wermelskirchen1_mz from bgp_ic_mz {
     neighbor fec0::a:cf:0:7 as 65530;
    };
