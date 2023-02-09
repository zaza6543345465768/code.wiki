EstSwitch Icon = 
 SWITCH(
     TRUE(),
     [EstCurrent Month Value]>[EstPrevious Month Value],"TriangleHigh",
     [EstCurrent Month Value]<[EstPrevious Month Value],"TriangleLow",
     [EstCurrent Month Value]=[EstPrevious Month Value],"GreyArrowRight",
     [EstPrevious Month Value]&& [EstCurrent Month Value] = "0","SymbolLow"
 )