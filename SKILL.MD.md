Dont write skills manually let claude code do it for you - it has skill-creator

  - ~/.claude/plugins/ – holds plugin packages (including any custom skills you add).                                                               
  - ~/.claude/plugins/skills/ – is the sub‑directory where the runtime looks for skill definitions that are not part of the built‑in core set.
  - ~/.claude/skills/ – is reserved for the built‑in, shipped skills that come with Claude Code itself. Keeping your own skill in the plugins area  
  prevents it from being overwritten when the product updates and makes it easy to version‑control or share separately.  


⏺ Why the skill didn’t appear in the /skills UI                                                                                                     
                                                                                                                                                    
  1. Location matters –                                                                                                                             
  ~/.claude/plugins/ is the plugins area. Skills that live there are not auto‑loaded into the main skill list until the plugin system is told to    
  scan (or the app is restarted).                                                                                                                   
  2. Built‑in skills live under ~/.claude/skills/. Those are loaded automatically every time Claude Code starts, which is why they show up          
  immediately in the /skills dialog.                                                                                                                
                  
  So a skill under ~/.claude/plugins/skills/ is still valid, it just needs a tiny “registration” step.                                              
                  
  ---                                                                                                                                               
  How to make the skill visible
                                                                                                                                                    
  Option 1 – Refresh the plugin system (no move needed)
                                                                                                                                                    
  # From any terminal inside the Claude Code session                                                                                                
  claude plugins refresh                                                                                                                            
                                                                                                                                                    
  What it does: forces Claude Code to re‑scan the ~/.claude/plugins/ tree, registers any new skills, and updates the UI. After the command finishes,
   open /skills again – ravt-test-pm-cli should be listed.                                                                                          
                                                                                                                                                    
  If you prefer a UI‑only approach, simply restart Claude Code (quit and launch the app again). The startup routine also performs the refresh.  