# Why the rewrite

To begin, we must discuss why bgpsimulator was built as a separate repo rather than continuing with BGPy.

When BGPy was initially designed, there were only 3-4 policies that we intended on using it for. BGP, ROV, and ROV++ variants. As time went on, we added more and more, to the point where there were over 20 security policies, resulting in over 40 different classes that can do BGP.

We wrote other portions of the repository in the same way. We tried to make everything as extendable as possible, but that simply resulted in a very large amount of permutations of inheritance, where literally every single function was meant to be a hook function. The BGP tools also spanned multiple repos, where we had BGPy which relied on the ROAChecker, which relied on the ROATrie, which relied on lib_cidr_trie, which was populated by the ROACollector, on and on. 

The feedback that was received basically from everyone that used it was that the extendability was great, but it had a very high learning curve to say the least. And when we looked at how BGPy was used across the various research papers and projects it was a part of, almost exclusively BGPy was forked, and the source code was modified, rather than extended in a subclass as it was intended.

With this in mind, I wanted this rewrite to focus on two key aspects: ease-of-use, and extensions through forking rather than through subclassing (which is how pretty much everyone used it).

There were also several key design features that severly hindered us later on. From a high level, the decision to use YAML to go to and from python classes was a mistake. It meant that any time there was any change to any attributes in a class, all the tests would break since the YAML would have a different structure. That lead to almost every feature resulting in a backwards compatability breaking release. Instead, the new simulator uses JSON, which makes so much more sense and won't result in backwards compatibility breaking changes.

Other design decisions (beyond unnecessary inheritance and complexity) which I'll go into detail later on:
* The decision to use attackers and victims (vs just attackers)
* The decision to use a recv_q instead of just duplicating the local rib
* the decision to use a prefix_subprefix_dict
* The decision to support withdrawals
* Many more minor issues.

So what is the new end result?

An very simple repository with __ all __ the same capabilities as BGPy... with extra features! By getting rid of the crazy inheritance, I was able to rebuild this entire simulator in Rust, which is 10-100x faster. The Rust crate for bgpsimulator XXX LINK HERE mirrors almost exactly the way that the Python version is built.

Additionally, both of these simulators hook into bgpsimulator.com! By having a Rust simulator, I'm able to package this into WASM, and host the entire thing on the client-side. That means every simulation that you could run in BGPy, you can literally run in your browser without downloading anything. Additionally, since JSON is now used instead of YAML (which works with the website) every single diagram, every single system test, gets a link to an interactive webpage where you can see your policies working interactively. Definitively go check it out if you haven't already!