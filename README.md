# The parity obstruction for locating-dominating codes in cycles

[Original question / 原题](https://www.utupub.fi/server/api/core/bitstreams/f9c72690-a7da-4f84-9048-b23bed43c55d/content)

If n≡3 (mod 6), every radius-r locating-dominating code C in the n-cycle has at least n/3+1 codewords, for every positive integer r. This proves Conjecture 5.4 of Exoo, Junnila and Laihonen. Combined with their upper bound, it gives the exact value n/3+1 whenever their construction applies. [Original paper, §§4–5](https://www.utupub.fi/server/api/core/bitstreams/f9c72690-a7da-4f84-9048-b23bed43c55d/content)

Put Z=V∖C, c=|C| and z=|Z|. If z≤1 the bound is immediate. Otherwise list the vertices of Z in cyclic order and write I_i for the set of codewords within distance r of its ith vertex. These traces are pairwise distinct. For a fixed codeword, the vertices it covers form a cyclic interval, possibly the entire cycle. Its indicator therefore changes at most twice on a circuit of the listed vertices. Summing over codewords gives

    z ≤ Σ_i |I_i △ I_(i+1)| ≤ 2c,

where the last and first traces are compared as well. Thus n≤3c.

Suppose n=3c. There are 2c traces, and every transition changes exactly one codeword. Their cardinalities alternate in parity, so exactly c traces have odd cardinality, and their total size is congruent to c modulo two.

Now count this same total by graph edges. Join distinct cycle vertices at distance at most r. Because n is odd, each vertex has even degree (its neighbors occur in opposite pairs), including when the graph is complete. The total size of the traces equals the number of edges from C to Z. The sum of degrees over C is even, and the edges internal to C contribute twice. The cut therefore has even size. This forces c even, whereas n≡3 (mod 6) makes n/3 odd. Equality is impossible, proving the claim. AI-assisted proof for independent review.
