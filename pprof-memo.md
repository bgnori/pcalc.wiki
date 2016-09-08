測定結果

    (pprof) top 
    801.81s of 1104.40s total (72.60%)
    Dropped 258 nodes (cum <= 5.52s)
    Showing top 10 nodes out of 83 (cum >= 296.99s)
          flat  flat%   sum%        cum   cum%
       232.89s 21.09% 21.09%    373.38s 33.81%  runtime.mallocgc
       144.27s 13.06% 34.15%    474.35s 42.95%  github.com/bgnori/npoker.(*CardRanking).calcPairwise
        97.57s  8.83% 42.99%    237.81s 21.53%  runtime.makeslice
        78.66s  7.12% 50.11%     78.66s  7.12%  runtime.(*mspan).sweep.func1
        57.60s  5.22% 55.32%    147.12s 13.32%  runtime.newarray
        43.53s  3.94% 59.26%    122.40s 11.08%  runtime.heapBitsSweepSpan
        40.33s  3.65% 62.92%     40.33s  3.65%  runtime.prefetchnta
        39.42s  3.57% 66.49%     68.46s  6.20%  runtime.growslice
        37.22s  3.37% 69.86%    152.84s 13.84%  github.com/bgnori/npoker.(*CardRanking).calcStraightSubWith
        30.32s  2.75% 72.60%    296.99s 26.89%  runtime.newobject


 * loopをいっぱい回している。

 * 計算のための下準備。もっとサボれるはず。

    
    func (cr *CardRanking) calcPairwise() {
    	cr.highcards = make([]Index, 0, 5)
    	cr.pairs = make([][][]Index, RANKS)
    	cr.threes = make([][][]Index, RANKS)
    	cr.fours = make([][][]Index, RANKS)
    
    	for r := HIACE; r > ACE; r -= 1 {
    		for _, s := range SuitPermOne() {
    			if !cr.isSameRankWithLastItem(r, cr.highcards) && cr.cards[r][s[0]] != NullIndex {
    				cr.highcards = append(cr.highcards, cr.cards[r][s[0]])
    			}
    		}
    		for _, s := range SuitPermTwo() {
    			//fmt.Println(s)
    			p := cr.cards[r][s[0]]
    			q := cr.cards[r][s[1]]
    			if p != NullIndex && q != NullIndex {
    				if cr.pairs[r] == nil {
    					cr.pairs[r] = make([][]Index, 0)
    				}
    				cr.pairs[r] = append(cr.pairs[r], []Index{p, q})
    			}
    		}
    		for _, s := range SuitPermThree() {
    			//fmt.Println(s)
    			x := cr.cards[r][s[0]]
    			y := cr.cards[r][s[1]]
    			z := cr.cards[r][s[2]]
    			if x != NullIndex && y != NullIndex && z != NullIndex {
    				if cr.threes[r] == nil {
    					cr.threes[r] = make([][]Index, 0)
    				}
    				cr.threes[r] = append(cr.threes[r], []Index{x, y, z})
    			}
    		}
    		for _, s := range SuitPermFour() {
    			//fmt.Println(s)
    			a := cr.cards[r][s[0]]
    			b := cr.cards[r][s[1]]
    			c := cr.cards[r][s[2]]
    			d := cr.cards[r][s[3]]
    			if a != NullIndex && b != NullIndex && c != NullIndex && d != NullIndex {
    				if cr.fours[r] == nil {
    					cr.fours[r] = make([][]Index, 0)
    				}
    				cr.fours[r] = append(cr.fours[r], []Index{a, b, c, d})
    			}
    		}
    	}
    }


