# Temporäre Seite zum gemeinsamen Entwickeln
**wird später (wenn fertig) in die config-Seiten verlegt**

Start mit der Hamburger config (http://wiki.freifunk.net/Freifunk_Hamburg/Gateway#bird6_routing_daemon) und langsames Anpassen an unsere Situation

## self_net_funcs.inc

    #file self_net_funcs.inc

    function is_wimz_self_nets() {
        return (net ~ [wi_prefix_plus,
                       mz_prefix_plus]);
    }
    
    function is_wi_self_net() {
        return (net ~ [wi_prefix_plus]);
    }
    
    function is_mz_self_net() {
        return (net ~ [wi_prefix_plus]);
    }

## kernel_integration.inc

    #file kernel_integration.inc

    # necessary to inform bird about devices
    protocol device {
        scan time 30;
    };
    # learn about directly connected community subnets
    protocol direct wimz_subnets {
        interface wi_prefix;
        interface mz_prefix;
        table ic;
    };

    protocol kernel kernel_wi {
        scan time 30;
        import none;
        export filter {
            if is_wimz_self_nets() then
                reject;
            krt_prefsrc = wi_addr_wi;
            accept;
        };
        table ic;
        kernel table 56;
    };

    protocol pipe wi2mz {
        import all;
        export none;
        table ic_mz;
        peer table ic;
    };

    protocol kernel kernel_mz {
        scan time 30;
        import none;
        export filter {
            if is_wimz_self_nets() then
                reject;
            krt_prefsrc = mz_addr_mz;
            accept;
        };
        table ic_mz;
        kernel table 37;
    };

## bird IPv4:

    define wi_addr_ic     = 10.207.0.56;   # lotuswurzel = wiesbaden1
    define wi_addr_wi     = 10.56.0.23;
    define mz_addr_mz     = 10.37.0.23;
    define wi_prefix      = 10.56.0.0/16;
    define wi_prefix_plus = 10.56.0.0/16+;
    define mz_prefix      = 10.37.0.0/16;
    define mz_prefix_plus = 10.37.0.0/16+;

    router id 10.207.0.56;
    
    table ic; # BGP Peerings 4 wi (ICVPN) and local wimz nets
    table ic_mz; # BGP Peerings 4 mz (ICVPN) - copy of ic
    
    function is_freifunk_dn42() {
        return (net ~ [
            10.0.0.0/8{12,32},
            172.22.0.0/15+,
            172.31.0.0/16
            ]);
    }
    
    # self_net_funcs.inc needs:
    # wi_prefix, mz_prefix, wi_prefix_plus, mz_prefix_plus
    include "self_net_funcs.inc";
    
    # kernel_integration.inc needs:
    # wi_prefix, mz_prefix, wi_addr_wi, mz_addr_mz,
    # is_wimz_self_nets(), ic, ic_mz
    include "kernel_integration.inc";
    
    # templates for iBGP
    template bgp bgp_ibgp_wi {
        local wi_addr_wi as 65036;
        table ic;
        import all;  # EXPERIMENT !!!!!
        export where source = RTS_BGP;
        direct;
        gateway direct;
    };
    
    # templates for eBGP
    template bgp ebgp_ic {
        local wi_addr_ic as 65036;
        table ic;
        import where (is_freifunk_dn42() && !is_wimz_self_nets());
        export filter {
            if is_wi_self_net() then {  # own nets
    #            bgp_path.delete(65036);
    #            bgp_path.prepend(65036);
                bgp_path.prepend(65036);
                accept;
            }
            if is_mz_self_net() then {  # foreign mz nets
                bgp_path.delete(65036);
                bgp_path.prepend(65037);
                bgp_path.prepend(65036);
                accept;
            }
            if source = RTS_BGP then {
                accept;
            }
            reject;
        };
        direct;
    };
    
    # P E E R I N G S
    # iBGP 
    
    #protocol bgp wiesbaden2 from bgp_ibgp_wi { # hinterschinken ???
    #    neighbor 10.56.0.5 as 65036;
    #};
    
    # P E E R I N G S
    # eBGP (siehe IPv6)
    
    protocol bgp Augsburg1 from ebgp_ic {
        neighbor 10.207.0.17 as 65050;
    };
    
    protocol bgp Augsburg2 from ebgp_ic {
        neighbor 10.207.0.68 as 65050;
    };
    
    protocol bgp BadZwischenahn1 from ebgp_ic {
        neighbor 10.207.0.26 as 65025;
    };
    
    protocol bgp basel1 from ebgp_ic {
        neighbor 10.207.5.1 as 65090;
    };
    
    #protocol bgp Bayreuth1 from ebgp_ic {
    #    neighbor 10.207.0.28 as 65025;
    #};
    
    protocol bgp Berlin1 from ebgp_ic {
        neighbor 10.207.0.5 as 44194;
    };
    
    protocol bgp Bielefeld1 from ebgp_ic {
        neighbor 10.207.0.59 as 65529;
    };
    
    protocol bgp Bielefeld2 from ebgp_ic {
        neighbor 10.207.0.67 as 65529;
    };
    
    protocol bgp braunschweig1 from ebgp_ic {
        neighbor 10.207.0.40 as 65380;
    };
    
    protocol bgp braunschweig2 from ebgp_ic {
        neighbor 10.207.0.41 as 65380;
    };
    
    debug commands 2;
    
    protocol bgp Bremen2 from ebgp_ic {
        neighbor 10.207.0.196 as 65196;
        debug { states,interfaces,events };
    };
    
    protocol bgp Chemnitz1 from ebgp_ic {
        neighbor 10.207.0.36 as 65053;
    };
    
    protocol bgp darmstadt1 from ebgp_ic {
        neighbor 10.207.0.218 as 65038;
    };
    
    protocol bgp darmstadt2 from ebgp_ic {
        neighbor 10.207.0.219 as 65038;
    };
    
    protocol bgp dreilaendereck1 from ebgp_ic {
        neighbor 10.207.0.75 as 65043;
    };
    
    protocol bgp Dresden1 from ebgp_ic {
        neighbor 10.207.0.19 as 65051;
    };
    
    protocol bgp Dresden2 from ebgp_ic {
        neighbor 10.207.0.20 as 65051;
    };
    
    protocol bgp flensburg1 from ebgp_ic {
        neighbor 10.207.0.129 as 65056;
    };
    
    protocol bgp flensburg2 from ebgp_ic {
        neighbor 10.207.0.128 as 65056;
    };
    
    protocol bgp Franken1 from ebgp_ic {
        neighbor 10.207.0.23 as 65024;
    };
    
    protocol bgp Franken2 from ebgp_ic {
        neighbor 10.207.0.24 as 65024;
    };
    
    protocol bgp Franken3 from ebgp_ic {
        neighbor 10.207.0.31 as 65024;
    };
    
    protocol bgp Frankfurt1 from ebgp_ic {
        neighbor 10.207.0.35 as 65026;
    };
    
    protocol bgp Freiburg1 from ebgp_ic {
        neighbor 10.207.0.21 as 65060;
    };
    
    protocol bgp graz1 from ebgp_ic {
        neighbor 10.207.1.2 as 65048;
    };
    
    protocol bgp graz2 from ebgp_ic {
        neighbor 10.207.1.3 as 65048;
    };
    
    protocol bgp Gronau1 from ebgp_ic {
        neighbor 10.207.0.55 as 65526;
    };
    
    protocol bgp Gronau2 from ebgp_ic {
        neighbor 10.207.0.60 as 65526;
    };
    
    #protocol bgp Grossdraxdorf from ebgp_ic {
    #    neighbor 10.207.0.25 as 65025;
    #};
    
    protocol bgp guetersloh1 from ebgp_ic {
        neighbor 10.207.0.132 as 65533;
    };
    
    protocol bgp guetersloh2 from ebgp_ic {
        neighbor 10.207.0.133 as 65533;
    };
    
    protocol bgp guetersloh3 from ebgp_ic {
        neighbor 10.207.0.134 as 65533;
    };
    
    protocol bgp Halle1 from ebgp_ic {
        neighbor 10.207.0.13 as 65046;
    };
    
    protocol bgp Halle2 from ebgp_ic {
        neighbor 10.207.0.14 as 65046;
    };
    
    protocol bgp hamburg01 from ebgp_ic {
        neighbor 10.207.0.62 as 65112;
    };
    
    protocol bgp hamburg05 from ebgp_ic {
        neighbor 10.207.0.65 as 65112;
    };
    
    protocol bgp Hannover1 from ebgp_ic {
        neighbor 10.207.0.22 as 65511;
    };
    
    protocol bgp Jena1 from ebgp_ic {
        neighbor 10.207.0.33 as 65055;
    };
    
    protocol bgp Jena2 from ebgp_ic {
        neighbor 10.207.0.66 as 65055;
    };
    
    protocol bgp kbu from ebgp_ic {
        neighbor 10.207.0.57 as 65528;
    };
    
    protocol bgp Koblenz from ebgp_ic {
        neighbor 10.207.0.32 as 65032;
    };
    
    protocol bgp Leipzig1 from ebgp_ic {
        neighbor 10.207.0.1 as 65041;
    };
    
    protocol bgp Leipzig2 from ebgp_ic {
        neighbor 10.207.0.2 as 65041;
    };
    
    protocol bgp Ljubljana1 from ebgp_ic {
        neighbor 10.207.3.23 as 65023;
    };
    
    protocol bgp Ljubljana2 from ebgp_ic {
        neighbor 10.207.3.30 as 65023;
    };
    
    protocol bgp Luebeck1 from ebgp_ic {
        neighbor 10.207.0.130 as 65052;
    };
    
    protocol bgp Luebeck2 from ebgp_ic {
        neighbor 10.207.0.131 as 65052;
    };
    
    protocol bgp luenen from ebgp_ic {
        neighbor 10.207.0.34 as 65034;
    };
    
    protocol bgp magdeburg1 from ebgp_ic {
        neighbor 10.207.39.1 as 65039;
    };
    
    protocol bgp magdeburg2 from ebgp_ic {
        neighbor 10.207.39.2 as 65039;
    };
    
    protocol bgp moehne1 from ebgp_ic {
        neighbor 10.207.0.120 as 65057;
    };
    
    protocol bgp muenchen1 from ebgp_ic {
        neighbor 10.207.0.80 as 65080;
    };
    
    protocol bgp Oldenburg1 from ebgp_ic {
        neighbor 10.207.0.27 as 65513;
        debug { states,interfaces,events };
    };
    
    protocol bgp Oldenburg2 from ebgp_ic {
        neighbor 10.207.0.38 as 65513;
    };
    
    protocol bgp ostholstein1 from ebgp_ic {
        neighbor 10.207.0.135 as 65152;
    };
    
    protocol bgp rheinland0 from ebgp_ic {
        neighbor 10.207.0.76 as 65078;
    };
    
    protocol bgp rheinland1 from ebgp_ic {
        neighbor 10.207.0.77 as 65078;
    };
    
    protocol bgp rheinland2 from ebgp_ic {
        neighbor 10.207.0.78 as 65078;
    };
    
    protocol bgp RheinNeckar from ebgp_ic {
        neighbor 10.207.0.142 as 76118;
    };
    
    protocol bgp ruhrgebiet1 from ebgp_ic {
        neighbor 10.207.0.79 as 65079;
    };
    
    #protocol bgp stuttgart from ebgp_ic {
    #    neighbor 10.207.0.11 as 65045;
    #};
    
    protocol bgp Treuenbrietzen from ebgp_ic {
        neighbor 10.207.0.18 as 65045;
    };
    
    protocol bgp Weimar1 from ebgp_ic {
        neighbor 10.207.0.3 as 65042;
    };
    
    protocol bgp Weimar2 from ebgp_ic {
        neighbor 10.207.0.4 as 65042;
    };
    
    protocol bgp Wermelskirchen1 from ebgp_ic {
        neighbor 10.207.0.7 as 65530;
    };
    
    protocol bgp Wermelskirchen2 from ebgp_ic {
        neighbor 10.207.0.8 as 65530;
    };
    
    protocol bgp weststeiermark1 from ebgp_ic {
        neighbor 10.207.0.51 as 65054;
    };
    
    protocol bgp wuppertal1 from ebgp_ic {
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
