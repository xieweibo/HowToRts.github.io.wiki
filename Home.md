Pathfinding:

slides: http://gdcvault.com/play/1018230/The-Next-Vector-Improvements-in
video: http://gdcvault.com/play/1018262/The-Next-Vector-Improvements-in

http://www.gamasutra.com/blogs/MatthewKlingensmith/20130907/199787/Overview_of_Motion_Planning.php

http://www.gamasutra.com/view/feature/3096/toward_more_realistic_pathfinding.php

http://www.gamedev.net/page/resources/_/technical/artificial-intelligence/smarter-steering-using-context-for-direction-r3149
http://www.red3d.com/cwr/steer/
http://www.altdevblogaday.com/2011/04/14/steering-youre-doing-it-wrong/

spring rts flowfields and other pathing experiments
http://springrts.com/phpbb/viewtopic.php?f=21&t=27854
http://springrts.com/phpbb/viewtopic.php?f=21&t=31100&start=20

Original flowfield docs (aka continuum crowds)
http://www.aaai.org/Papers/AIIDE/2008/AIIDE08-031.pdf
http://grail.cs.washington.edu/projects/crowd-flows/

http://www2.cs.uregina.ca/~anima/408/Notes/Crowds/HybridVectorFieldPathfinding.pdf

http://gamma.cs.unc.edu/DenseCrowds/
http://gamma.cs.unc.edu/CA/
http://gamma.cs.unc.edu/lookahead/

Something like RVO could be good for local collision avoidance
http://digestingduck.blogspot.co.nz/2010/03/custom-hrvo.html
http://gamma.cs.unc.edu/RVO2/
http://gamma.cs.unc.edu/HRVO/
http://rvo-unity.chezslan.fr/ (c# code)

http://www.seas.upenn.edu/~mubbasir/projects-egocentric.html

collision avoidance
http://gamedevelopment.tutsplus.com/tutorials/understanding-steering-behaviors-collision-avoidance--gamedev-7777
In Spring https://github.com/spring/spring/blob/develop/rts/Sim/MoveTypes/GroundMoveType.cpp#L988 (GetObstacleAvoidanceDir)

Some bugs, but a well written article
http://coldconstructs.com/2013/10/flow-field-pathfinding-with-flocking/

On the GPU
https://www2.ati.com/misc/siggraph_asia_08/GPUCrowdSimulation.pdf
http://s08.idav.ucdavis.edu/shopf-crowd-simulation-in-froblins.pdf
http://www.youtube.com/watch?v=p7PlQ-q17tM (6:50)
http://www2.ati.com/misc/siggraph_asia_08/GPUCrowdSimulation_SLIDES.pdf

https://helmutduregger.wordpress.com/2011/11/21/simulation-of-large-and-dense-crowds-on-the-gpu-using-opencl/

Colaborative Diffusion:
http://www.cs.colorado.edu/~ralex/papers/PDF/OOPSLA06antiobjects.pdf

SupCom2:
http://www.wildfiregames.com/forum/index.php?showtopic=16018

Combining circles
Calculating:
http://mathworld.wolfram.com/Circle-CircleIntersection.html
http://codeforces.com/blog/entry/2111
Rendering:
(Basically draw all circles outlines, then erase inside all circles.)
http://stackoverflow.com/questions/10414140/java-making-an-outline-of-multiple-shapes
http://stackoverflow.com/questions/7490093/drawing-outline-of-intersecting-circles
http://msdn.microsoft.com/en-us/library/windows/desktop/dd756653(v=vs.85).aspx
http://msdn.microsoft.com/en-us/library/ms746682(v=vs.110).aspx
http://bytes.com/topic/c-sharp/answers/251226-help-how-get-outline-graphicspath
http://stackoverflow.com/questions/1592285/outline-a-path-with-gdi-in-net
http://stackoverflow.com/questions/2339287/c-sharp-gdi-union-outline-of-overlapping-ellipses

Line of site:
http://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm
http://www.codeproject.com/Articles/15604/Ray-casting-in-a-2D-tile-based-environment
http://www.gamedev.net/topic/595457-line-of-sight-fog-of-war-in-rts/
http://www.redblobgames.com/articles/visibility/

Other cool tech
http://forrestthewoods.com/the-tech-of-planetary-annihilation-chronocam/
http://www.gamasutra.com/blogs/AlessandroAlinone/20131127/205705/Optimizing_Multiplayer_3D_Game_Synchronization_Over_the_Web.php
http://aigamedev.com/open/tutorial/influence-map-mechanics/

WebRTC
http://www.html5rocks.com/en/tutorials/webrtc/basics/#toc-rtcdatachannel
UDP/TCP Notes http://stackoverflow.com/questions/18897917/does-webrtc-use-tcp-or-udp

Example:
http://simpl.info/rtcdatachannel/
http://peerjs.com/

Native Clients:
https://groups.google.com/forum/#!topic/discuss-webrtc/wezqvvMqoSE
http://stackoverflow.com/questions/17503585/list-of-pure-webrtc-client-libs

Node (No SCTP Support yet) https://github.com/js-platform/node-webrtc
Blocking issue node-webrtc/node-webrtc#5
Blocked by https://code.google.com/p/webrtc/issues/detail?id=2253
Maybe support soon https://code.google.com/p/webrtc/source/detail?r=5459

Asking for unreliable (udp-like) transport:
https://github.com/js-platform/p2p/blob/develop/client/p2p-client.js#L3774

Libs for building:
SDP http://en.wikipedia.org/wiki/Session_Description_Protocol
STUN http://www.stunprotocol.org/
Sctp (for unreliable data) http://www.bluestop.org/SctpDrv/