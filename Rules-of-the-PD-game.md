![A picture is worth 1000 words](http://www.acting-man.com/blog/media/2014/11/prisoners_dilemma.jpg)

For a 2 player game:
* each player can choose a single action without knowing what the other player is choosing
* the set of actions is: #{:defect :cooperate}
* the outcomes are:
   * {:p1 :defect :p2 :defect} ==> {:p1 1 :p2 1}
   * {:p1 :defect :p2 :cooperate} ==> {:p1 0 :p2 5}
   * {:p1 :cooperate :p2 :cooperate} ==> {:p1 3 :p2 3}

[For more details](http://en.wikipedia.org/wiki/Prisoner%27s_dilemma)
