Welcome to the String-teory wiki!
bpm 140
d1
  $ fast 2
  $ stack [
      --- slow 2 $ p
      " 100100100100101<01>" $ m 36,
      m "36(<1>,8)" # c 0
      m "~38",
      m "~42 ~42"
      (# rgain 1.1 0.8) $ m "42 42 42
      42"
      (# rgain 0.8 1.1) $ p "1*<8!3
      16>" $ m "{6 53!7 27!3 }%8" #
      "~"
  ]
  #  "drums"


d2
       ---$ p "1001 1010 101 100"
      --- $ off 0,25 (+ up 12)
     -----$ sometimesBy 0,3 (+ up 12)
     -----$ fast2
      $ mask
      $ p "1_1_1"
      $ note "q2"
       # "sub"#c2
       + up"< 03>
       12" --- moog
     --+ up"{0 3 5 7}%8"
     --# legato 0,5


d7
     $ (0.04<~)
 ---$ something (jiux((# speed "_
    1"),(# legato 1)))
   $ fast2
   $ slice 8(
   " {1}%8"
 ---+
 ---"{0 12!5}%8"
 ---+
  --+
  --"{0 1 2 3 4 5 6 7}%4"
  )
    "breaks 125"
    # speed"2"
  --#legato 0,5
 ---#speed "<1! 3 2>"

d2
   --p"1(<3 5>8)"
   $ note "a2"
   # "sub"
   + up "<0 3>/2 "
  # c 2
  --+ up 1

  
d8
   $ note "a4"
   # "ooos"
   + up "[0,<3!25!3>,10]"
    

d3
      ---$ p "1001 1010 101 100"
      --- $ off 0,25 (+ up 12)
     -----$ sometimesBy 0,3 (+ up 12)
     -----$ fast2
      $ mask
      $ p "1_1_1"
      $ note "q2"
       # "synth" # c 1
       # "sub"#c2
       + up"< 03>
       12" --- moog
     --+ up"{0 3 5 7}%8"
     --# legato 0,5


     
  

d3
   $ fast2
   off (1/4) (+ up12)
   $ note "q3"
   # "synth" 
   + up  "{ 0 2 <5 5 5 7 7 12 15 17 19
    24>}%8"
   # c 3
   # legato 1 ---ft


d3
   $ off 0,25( + up 12)
   $ sometimesBy 0,3 ( + up 12)
   $ note "q3"
    # "synth" # c 2
    + up "{ 0 3 5 7 10 }%<8!3 16>"
     # legato 0,5 ---vibes



d10
   $ fast2
   $ stack [
   off (0,25) (#"gatel")
   $ p "[0011]*2"
  --$ p"[000111]*2"
   $ m "36"
   # "gater" +
   ] legato 0,2
    
   


d11

$ fast 2


$ swingBy 0.05 4
$ stack [

 p "1(<3  6  5  7  16 <8)"
$ (# gain (range 0.4+1.5 (slow 
"<0.3>/2" perlin )))
$ m 60 #  "drums" # midichan 2
up "{10!3 22!3 33!4 55 0!10}%16"
.
p "1(<3 <7 2>>,8)"
$ (# gain ( range 1.3 0.5 (slow
"<0.4 0.6 0.3>/2 sine)))
$ m 50 # "drums" midichan 3
+ up "{20!5 40!7}%16"
]