Erlang
------
* rebar needs to be installed
* Tested with [kerl](https://github.com/yrashk/kerl) installation of erlang release R16B03-1.

rebar.config:
-------------

* riak_core Release Tag 2.0.3

Dependencies:
-------------
The dependcies of riak core seem to be confilcting.

When e.g. folsom fails, edit the rebar.config file which has folsom as dependeny. 
E.g. here exometer_core:
Here replace:
 {folsom, "0.7.4p5", {git, "git://github.com/basho/folsom.git", {tag, "0.7.4p5"}}},
by 
 {folsom, ".*", {git, "git://github.com/basho/folsom.git", {tag, "0.7.4p5"}}},

and make again.

Note:
The dependencies are located in the deps folder.