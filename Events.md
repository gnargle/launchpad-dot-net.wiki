### OnLaunchpadKeyPressed, OnLaunchpadKeyDown, OnLaunchpadKeyUp
Simple events which are called when you press a key on the launchpad. KeyPressed calls both when you press and release the key, KeyDown is only on press, KeyUp is only on release.

**How to use:**  
`Interface lint = new Interface();`   
`lint.OnLaunchpadKeyPressed += new LaunchpadKeyEventHandler(testKeyEvent);`   
    
`void testKeyEvent(object sender, LaunchpadKeyEventArgs e)`   
`{`   
`  //Code here (EventArgs e contain GetX() and GetY() to get the pressed LED)`   
`}`   

###OnLaunchpadCCKeyPressed###
This works the same as above, only with LaunchpadCCKeyEventArgs. It currently does not work with the Launchpad MiniMk3, but should work fine with the regular launchpad. This event is triggered when you press one of the keys on the right-hand side of the launchpad that play an entire row of samples in Ableton.