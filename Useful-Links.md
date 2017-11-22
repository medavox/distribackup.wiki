<https://stackoverflow.com/questions/9478023/is-the-git-binary-diff-algorithm-delta-storage-standardized/9478566#9478566>

[Bup](https://github.com/bup/bup)
===

Solves the problem of how split changes into chunks

* [Bupsplit.c](https://github.com/bup/bup/blob/master/lib/bup/bupsplit.c), which (probably) contains the useful bits
* [Bup's Design](https://raw.githubusercontent.com/bup/bup/master/DESIGN)

Rsync
===

Sends the minimum amount of data over the network to update a file

* [How Rsync Works](https://rsync.samba.org/how-rsync-works.html)

Git
===

Solves the problem of how to store incremental changes to a collection of files in an efficient(sort of) way

* [Git Internals -- Git Objects](https://www.git-scm.com/book/en/v2/Git-Internals-Git-Objects)
* [Technical Documentation](https://github.com/git/git/tree/master/Documentation/technical)
* From-scratch implementation of Git in javascript, as a learning exercise: <https://gitlet.maryrosecook.com>
* Accompanying article: [Git from the Inside Out](https://codewords.recurse.com/issues/two/git-from-the-inside-out)

Binary diff tools/algorithms
===

* Interesting [Blog Article](https://cedarandthistle.wordpress.com/2009/11/06/on-binary-delta-algorithms/)
* bsdiff
    - A promising-looking fork of bsdiff, for size: <https://github.com/thoughtpolice/minibsdiff>
    - link to general info page: <http://justsolve.archiveteam.org/wiki/Bsdiff>
    - [another independent fork](https://github.com/mendsley/bsdiff) (might be abandoned)
* 
* Xdelta [Wikipedia page](https://en.wikipedia.org/wiki/Xdelta), [GitHub](https://github.com/jmacd/xdelta)
* Two forum threads about some guys' binary diff engines, which work on large files (hopefully)
<https://encode.ru/threads/1357-A-fast-diffing-engine> And <https://encode.ru/threads/1164>

[uTP](https://en.wikipedia.org/wiki/Micro_Transport_Protocol)
===
* [Original implementation](https://github.com/bittorrent/libutp)
* [Java implementation](https://sourceforge.net/projects/javautp/files/?source=navbar)
* [Another Java implementation](https://github.com/iiljkic/utp4j)
* [BEP page](http://www.bittorrent.org/beps/bep_0029.html)

Relevant BitTorrent Enhancement Proposals (BEPs)
===

* [Index of BEPs](http://bittorrent.org/beps/bep_0000.html)
* [DHT Protocol](http://www.bittorrent.org/beps/bep_0005.html)
* [The BitTorrent Protocol Specification](http://bittorrent.org/beps/bep_0003.html)
* [Peer Exchange](http://www.bittorrent.org/beps/bep_0011.html)

Maybe not-so-relevant BEPs
===

* [Extension for Peers to Send Metadata Files](http://www.bittorrent.org/beps/bep_0009.html)
* [Extension Protocol](bittorrent.org/beps/bep_0010.html)
* [Local Service Discovery](http://www.bittorrent.org/beps/bep_0014.html)
* [UDP Tracker Protocol](http://www.bittorrent.org/beps/bep_0015.html)
* [Tracker Returns Compact Peer List](http://www.bittorrent.org/beps/bep_0023.html)
* [BitTorrent as an incentivised economy](http://www.bittorrent.org/bittorrentecon.pdf)

Fuzzy Hashing (aka Perceptual hashing, similarity-varying hashing)
===
Wikipedia info: <https://en.wikipedia.org/wiki/Locality-sensitive_hashing>

* SDHash <http://roussev.net/sdhash/sdhash.html>, <https://github.com/sdhash/sdhash>
* SSDeep <http://forensicswiki.org/wiki/Ssdeep>, <https://ssdeep-project.github.io/ssdeep/>
* TLSH - Trend Micro Locality Sensitive Hash <https://github.com/trendmicro/tlsh>

Interesting, Possibly Useful Algorithms
===

* [Bloom Filters](https://en.wikipedia.org/wiki/Bloom_filter)
* [Rolling Hashes](https://en.wikipedia.org/wiki/Rolling_hash)
* [Nearest-Neighbour Search](https://en.wikipedia.org/wiki/Nearest_neighbor_search)

More Abstract Algorithms
---

* [Longest Common Subsequence Problem](https://en.wikipedia.org/wiki/Longest_common_subsequence_problem#Solution_for_two_sequences)
* [Delta Encoding](https://en.wikipedia.org/wiki/Delta_encoding)
* [Suffix Array](https://en.wikipedia.org/wiki/Suffix_array)
* [Data Differencing](https://en.wikipedia.org/wiki/Data_differencing)
* [git bitmaps](http://git.661346.n2.nabble.com/Using-bitmaps-to-accelerate-fetch-and-clone-td7567982.html)
* [generating binary diffs using stream compression](http://homac.cakelab.org/misc/xdiff/)

Other interesting software
===

* [Gitwatch](https://github.com/gitwatch/gitwatch)
* [GitTorrent](https://github.com/cjb/GitTorrent)
* [inotify tools](https://github.com/rvoicilas/inotify-tools)
* [bsdiff for java?](https://stackoverflow.com/questions/2546581/is-there-something-like-bsdiff-courgette-for-jar-files)
* [Veles](https://github.com/codilime/veles) - binary file visualisation tool