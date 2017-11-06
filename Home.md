Welcome to the EE-677-Static-Timing-Analysis wiki!

Things to do:

* Represent logic circuit using a dag along with tpd and tcd
* Use toposort in forward direction to find all ATs and in reverse to find RATs
* Compute slack = RAT - AT
* Report critical path and Fmax
* If possible generate a vcd dump for the output of the circuit

Important APIs:
*networkx : <https://networkx.github.io/documentation/networkx-2.0/>
//
*SchemDraw : <https://cdelker.bitbucket.io/SchemDraw/SchemDraw.html>


Resources : 

* <https://www.coursera.org/learn/vlsi-cad-layout/lecture/Ju5lx/logic-level-timing-sta-delay-graph-ats-rats-and-slacks>.
* <https://www.youtube.com/watch?v=d9tonQ0CAI4&index=2&list=PLUGkvWkzb6cUkOqCfMIsbMzdSLl9CBLRy>* 