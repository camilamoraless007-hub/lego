"""Original procedural toy-brick short. No Blender, external models or textures."""
import argparse
import json
import math
import os
from pathlib import Path
import random
import shutil
import subprocess
import time

from panda3d.core import (
    AmbientLight, DirectionalLight, Geom, GeomNode, GeomTriangles,
    GeomVertexData, GeomVertexFormat, GeomVertexWriter, LColor, LVector3,
    Material, NodePath, TextNode, TransparencyAttrib, loadPrcFileData
)

ROOT = Path(__file__).resolve().parent
PI = math.pi
TAU = 2 * PI

def rgb(h):
    h = h.lstrip("#")
    return tuple(int(h[i:i+2], 16) / 255 for i in (0, 2, 4))

def mix(a, b, p):
    return tuple(x + (y-x)*p for x,y in zip(a,b))

def ease(x):
    x = max(0, min(1, x))
    return x*x*(3-2*x)

def lerp(a, b, x):
    return a + (b-a)*x

def mesh(name, verts, norms, triangles):
    data = GeomVertexData(name, GeomVertexFormat.getV3n3(), Geom.UHStatic)
    v = GeomVertexWriter(data, "vertex")
    n = GeomVertexWriter(data, "normal")
    for p, q in zip(verts, norms):
        v.addData3(*p); n.addData3(*q)
    prim = GeomTriangles(Geom.UHStatic)
    for a,b,c in triangles:
        prim.addVertices(a,b,c)
    prim.closePrimitive()
    g = Geom(data); g.addPrimitive(prim)
    node = GeomNode(name); node.addGeom(g)
    return NodePath(node)

CACHE = {}
def rounded_box(w, d, h, r):
    key = ("box", w, d, h, r)
    if key in CACHE: return CACHE[key]
    half = (w/2, d/2, h/2)
    r = min(r, min(half)*.98)
    inner = tuple(s-r for s in half)
    verts=[]; norms=[]; tris=[]
    # Each face is sampled around the rounded perimeter. Shared surface normals
    # make the plastic edges smooth without requiring a custom GPU shader.
    for axis, u, v in [(0,1,2),(1,2,0),(2,0,1)]:
        for sign in (-1,1):
            coords = []
            for ax in (u,v):
                H=half[ax]; I=inner[ax]
                coords.append([-H,-I-r*.5,-I,0,I,I+r*.5,H])
            us,vs=coords
            start=len(verts)
            for y in vs:
                for x in us:
                    p=[0.,0.,0.]; p[axis]=sign*half[axis]; p[u]=x; p[v]=y
                    q=[max(-inner[i],min(inner[i],p[i])) for i in range(3)]
                    normal=LVector3(*(p[i]-q[i] for i in range(3)))
                    normal.normalize()
                    verts.append(tuple(q[i]+r*normal[i] for i in range(3)))
                    norms.append(tuple(normal))
            for j in range(6):
                for i in range(6):
                    a=start+j*7+i; b=a+1; c=a+7; d=c+1
                    tris.extend([(a,b,d),(a,d,c)] if sign>0 else [(a,d,b),(a,c,d)])
    CACHE[key] = mesh("rounded-plastic",verts,norms,tris)
    return CACHE[key]

def cylinder_mesh(radius,height,segments=24):
    key=("cyl",radius,height,segments)
    if key in CACHE:return CACHE[key]
    vs=[]; ns=[]; ts=[]
    # Rounded-looking sides, separately flat caps.
    for i in range(segments):
        a=TAU*i/segments; x,y=math.cos(a),math.sin(a)
        for z in (-height/2,height/2):
            vs.append((x*radius,y*radius,z)); ns.append((x,y,0))
    for i in range(segments):
        a=2*i;b=2*((i+1)%segments)
        ts.extend([(a,b,b+1),(a,b+1,a+1)])
    for sign in (-1,1):
        center=len(vs)
        vs.append((0,0,sign*height/2)); ns.append((0,0,sign))
        for i in range(segments):
            a=TAU*i/segments
            vs.append((radius*math.cos(a),radius*math.sin(a),sign*height/2)); ns.append((0,0,sign))
        for i in range(segments):
            a=center+1+i;b=center+1+(i+1)%segments
            ts.append((center,a,b) if sign>0 else (center,b,a))
    CACHE[key]=mesh("cylinder",vs,ns,ts)
    return CACHE[key]

MATERIALS={}
def painted(template,parent,pos,color,name="part",emissive=False):
    p=template.copyTo(parent); p.setName(name); p.setPos(*pos)
    color=tuple(color)
    key=(color,emissive)
    if key not in MATERIALS:
        mat=Material()
        mat.setAmbient(LColor(*color,1)); mat.setDiffuse(LColor(*color,1))
        mat.setSpecular(LColor(.34,.34,.34,1)); mat.setShininess(22)
        if emissive: mat.setEmission(LColor(*(c*.65 for c in color),1))
        MATERIALS[key]=mat
    p.setMaterial(MATERIALS[key],1)
    if emissive:
        p.setLightOff(); p.setColor(*color,1)
    return p

def box(parent,pos,size,color,r=.06,name="brick",emit=False):
    return painted(rounded_box(*size,r),parent,pos,color,name,emit)

def cyl(parent,pos,radius,height,color,name="stud",emit=False):
    return painted(cylinder_mesh(radius,height),parent,pos,color,name,emit)

def pivot(parent,name,pos=(0,0,0)):
    node=parent.attachNewNode(name);node.setPos(*pos);return node

DARK=rgb("#183740")
WHITE=rgb("#F8F6E8")
SHADOW=rgb("#8D563D")

def shadow(parent, x,y,dx,dy):
    n=parent.attachNewNode("soft-grounding-shadow")
    n.setPos(x,y,.025)
    verts=[]; norms=[]; tris=[]
    for i in range(40):
        a=TAU*i/40
        verts.append((math.cos(a)*dx,math.sin(a)*dy,0));norms.append((0,0,1))
    verts.append((0,0,0));norms.append((0,0,1))
    tris=[(40,i,(i+1)%40) for i in range(40)]
    p=mesh("contact",verts,norms,tris).copyTo(n)
    p.setLightOff();p.setColor(.22,.11,.07,.25)
    p.setTransparency(TransparencyAttrib.MAlpha);p.setDepthWrite(False);p.setBin("transparent",0)
    return n

class Explorer:
    def __init__(self,parent,conf):
        self.root=pivot(parent,"explorer")
        self.suit=rgb(conf["suit"]); self.trim=rgb(conf["trim"]); self.skin=rgb(conf["skin"])
        self.torso=pivot(self.root,"torso",(0,0,1.02))
        box(self.torso,(0,0,.47),(.83,.56,.86),self.suit,.11)
        box(self.torso,(0,-.31,.31),(.74,.08,.14),DARK,.035)
        box(self.torso,(0,-.36,.31),(.18,.07,.14),self.trim,.03)
        box(self.torso,(0,-.296,.62),(.40,.07,.30),self.trim,.035)
        box(self.torso,(0,-.35,.62),(.23,.04,.11),DARK,.02)
        # A backpack with studs and two contrasting straps.
        box(self.torso,(0,.43,.50),(.64,.36,.70),self.trim,.07)
        for x in (-.17,.17):
            cyl(self.torso,(x,.43,.89),.105,.09,self.suit)
            box(self.torso,(x,-.306,.75),(.09,.06,.20),DARK,.02)
        self.head=pivot(self.torso,"head",(0,0,1.02))
        box(self.head,(0,0,.33),(.72,.65,.66),self.skin,.16)
        box(self.head,(0,.085,.66),(.79,.70,.24),self.trim,.09)
        box(self.head,(0,-.24,.60),(.79,.43,.12),self.trim,.045)
        for side in (-1,1):
            box(self.head,(side*.165,-.335,.34),(.09,.045,.125),DARK,.029)
            box(self.head,(side*.149,-.362,.37),(.024,.018,.028),WHITE,.01)
        box(self.head,(0,-.339,.18),(.20,.045,.065),DARK,.03)
        box(self.head,(0,-.366,.198),(.13,.015,.025),WHITE,.008)
        self.arms=[];self.legs=[]
        for side in (-1,1):
            arm=pivot(self.torso,"arm",(side*.49,0,.75))
            box(arm,(side*.045,0,-.22),(.24,.34,.47),self.suit,.08)
            box(arm,(side*.045,0,-.47),(.26,.34,.15),self.trim,.045)
            box(arm,(side*.045,0,-.60),(.24,.30,.22),self.skin,.08)
            self.arms.append(arm)
            leg=pivot(self.root,"leg",(side*.235,0,1.03))
            box(leg,(0,0,-.41),(.37,.43,.74),mix(self.suit,DARK,.28),.06)
            box(leg,(0,-.10,-.87),(.43,.65,.25),DARK,.07)
            box(leg,(0,-.225,-.76),(.34,.20,.07),self.trim,.025)
            self.legs.append(leg)

    def pose(self,t,walk=0,bend=0,reach=0,cheer=0):
        s=math.sin(t*TAU*1.9)*walk
        self.root.setZ(.045*abs(s))
        self.torso.setP(15*bend)
        self.head.setP(12*bend)
        for i,side in enumerate((-1,1)):
            self.legs[i].setP(side*32*s)
            self.arms[i].setP(-side*23*s - 12*bend)
            self.arms[i].setR(side*3)
        self.arms[1].setP(-side*23*s-75*reach-110*cheer)
        self.arms[0].setP(22*s-18*bend-95*cheer)
        self.arms[0].setR(-20*cheer)
        self.arms[1].setR(20*cheer)

class Robot:
    def __init__(self,parent,conf):
        self.root=pivot(parent,"robot")
        shell=rgb(conf["shell"]); accent=rgb(conf["accent"]); self.light=rgb(conf["light"])
        self.body=pivot(self.root,"robot-body",(0,0,.45))
        box(self.body,(0,0,.43),(.85,.63,.75),shell,.12)
        box(self.body,(0,-.34,.43),(.47,.08,.42),DARK,.065)
        box(self.body,(0,-.39,.43),(.26,.04,.23),accent,.035)
        self.panel=box(self.body,(0,-.425,.43),(.16,.025,.13),self.light,.02,emit=True)
        self.head=pivot(self.body,"robot-head",(0,0,.88))
        box(self.head,(0,0,.28),(.95,.60,.53),shell,.13)
        box(self.head,(0,-.31,.29),(.76,.065,.36),DARK,.065)
        self.eyes=[]
        for x in (-.19,.19):
            self.eyes.append(box(self.head,(x,-.35,.30),(.18,.04,.12),self.light,.045,emit=True))
        box(self.head,(0,-.35,.19),(.15,.04,.04),self.light,.018,emit=True)
        cyl(self.head,(.28,0,.68),.06,.29,accent)
        self.antenna=box(self.head,(.28,0,.86),(.16,.16,.16),self.light,.055,emit=True)
        self.arms=[]
        for side in (-1,1):
            arm=pivot(self.body,"robot-arm",(side*.47,0,.60))
            box(arm,(side*.035,0,-.17),(.20,.27,.39),accent,.055)
            box(arm,(side*.035,0,-.38),(.26,.29,.20),shell,.05)
            self.arms.append(arm)
            box(self.root,(side*.24,0,.23),(.30,.42,.35),DARK,.05)
            box(self.root,(side*.24,-.10,.095),(.39,.56,.18),accent,.055)

    def pose(self,t,power,joy):
        self.body.setP(22*(1-power))
        self.head.setP(-19*(1-power))
        for e in [*self.eyes,self.panel,self.antenna]:
            e.setColor(*(mix((.14,.28,.27),self.light,power)),1)
        for i,side in enumerate((-1,1)):
            self.arms[i].setR(side*10)
            self.arms[i].setP(-95*joy+joy*12*math.sin(t*9+side))
        self.head.setH(joy*12*math.sin(t*5))
        self.root.setZ(.12*joy*abs(math.sin(t*8)))

def terrain(parent,conf,seed):
    rng=random.Random(seed)
    sand=rgb(conf["sand"]); earth=rgb(conf["ground"]); rock=rgb(conf["rock"])
    box(parent,(0,6,-.44),(38,44,.7),earth,.14)
    # A raised set of staggered modular tiles makes a physical toy diorama.
    for j in range(-3,8):
        for i in range(-4,5):
            x=i*1.72+.85*(j%2);y=j*1.30
            tint=mix(sand,earth,rng.uniform(.1,.45))
            box(parent,(x,y,-.085),(1.68,1.26,.17),tint,.035)
            if abs(x)>2.0 or j<-2 or j>3:
                for a in (-.5,.5):
                    for b in (-.32,.32):
                        cyl(parent,(x+a,y+b,.055),.13,.11,tint)
    # Rock stacks are handmade shapes assembled from bricks, not imported assets.
    for x,y,height in [(-3.5,2,3),(3.7,3.1,4),(-4.7,7.2,5),(4.5,8,5),(-2.5,12,4),(2.0,14,5),(-7,12,6),(6.5,13,6)]:
        for j in range(height):
            w=max(.7,2.0-j*.24)
            p=box(parent,(x+rng.uniform(-.20,.20),y+rng.uniform(-.16,.16),.22+j*.46),(w,1.45-j*.09,.47),mix(rock,earth,rng.random()*.65),.09)
            p.setH(rng.uniform(-8,8))
    for i in range(22):
        x=rng.uniform(-7,7);y=rng.uniform(-4,9)
        if abs(x)<2.5 and -3<y<3.5: continue
        s=rng.uniform(.20,.5)
        p=box(parent,(x,y,s*.38),(s,s*.8,s*.76),mix(rock,sand,rng.random()),.05)
        p.setH(rng.uniform(0,180))
    # Two small turquoise desert plants create a color contrast.
    for x,y in ((-2.7,-1.9),(2.7,1.6),(4.1,-2.8)):
        c=rgb("#478F82")
        box(parent,(x,y,.36),(.25,.30,.72),c,.07)
        box(parent,(x-.19,y,.45),(.46,.23,.21),c,.055)
        box(parent,(x-.35,y,.57),(.20,.23,.31),c,.04)
        box(parent,(x+.13,y,.28),(.36,.20,.18),c,.04)
    # Low hills near the horizon.
    for i in range(11):
        x=-19+i*3.7
        box(parent,(x,20+rng.uniform(-1,3),.7),(4.4,5,rng.uniform(2,5)),mix(rock,sand,.58),.35)

def title_overlay(base,text,scale,pos,color=(1,1,1,1)):
    tn=TextNode("caption");tn.setText(text);tn.setAlign(TextNode.ACenter)
    tn.setTextColor(*color);tn.setShadow(.025,.035);tn.setShadowColor(.12,.08,.06,.85)
    np=base.aspect2d.attachNewNode(tn);np.setScale(scale);np.setPos(*pos)
    return tn,np

def render(args):
    if args.width%2 or args.height%2: raise SystemExit("Width and height must be even.")
    if not shutil.which("ffmpeg"): raise SystemExit("Install FFmpeg and add it to PATH first.")
    story=json.loads(Path(args.story).read_text(encoding="utf-8"))
    # EGL/Mesa requires no display server on Linux. Windows uses its native pipe.
    prc=f"""
window-type offscreen
win-size {args.width} {args.height}
audio-library-name null
sync-video false
framebuffer-multisample 1
multisamples 4
textures-power-2 none
show-frame-rate-meter false
notify-level warning
"""
    if args.driver=="headless" or (args.driver=="auto" and os.name!="nt" and os.uname().sysname=="Linux"):
        prc+="\nload-display p3headlessgl\n"
    loadPrcFileData("",prc)
    from direct.showbase.ShowBase import ShowBase
    base=ShowBase(windowType="offscreen")
    if not base.win: raise RuntimeError("No rendering buffer: try --driver default or install Mesa EGL.")
    if (base.win.getXSize(),base.win.getYSize())!=(args.width,args.height):
        raise RuntimeError("Unexpected renderer size")
    base.disableMouse()
    sky=rgb(story["world"]["sky"])
    base.setBackgroundColor(*sky,1)
    base.camLens.setNearFar(.15,100)
    base.camLens.setFov(38)
    world=base.render
    ambient=AmbientLight("warm ambient");ambient.setColor((.58,.54,.49,1))
    world.setLight(world.attachNewNode(ambient))
    for name,col,hpr in (("key",(.90,.79,.66,1),(-35,-52,0)),("fill",(.28,.43,.54,1),(140,-25,0))):
        light=DirectionalLight(name);light.setColor(col)
        l=world.attachNewNode(light);l.setHpr(*hpr);world.setLight(l)
    terrain(world,story["world"],story.get("seed",18))
    hero=Explorer(world,story["hero"])
    bot=Robot(world,story["robot"])
    bot.root.setPos(.86,.40,0)
    hero_shadow=shadow(world,-1.1,-1.0,.48,.40)
    bot_shadow=shadow(world,.86,.40,.54,.42)
    # Rescue power cell: a stylized glow with a dark housing.
    cell=pivot(world,"power-cell")
    box(cell,(0,0,0),(.28,.28,.39),DARK,.05)
    box(cell,(0,-.04,0),(.22,.24,.24),rgb(story["robot"]["light"]),.045,emit=True)
    cyl(cell,(0,0,.23),.085,.08,rgb("#EDC565"))
    # Floating signal ring, animated on arrival to emphasize the story beat.
    halo=pivot(world,"signal")
    for i in range(12):
        angle=TAU*i/12
        p=box(halo,(.51*math.cos(angle),0,.51*math.sin(angle)),(.10,.07,.09),rgb("#9EFFE1"),.022,emit=True)
        p.setR(-angle*180/PI)
    caption,cp=title_overlay(base,"",.079,(0,0,-.83))
    caption.setWordwrap(12.3)
    caption.setCardColor(.07,.13,.15,.88)
    caption.setCardAsMargin(.28,.28,.13,.13)
    caption.setCardDecal(True)
    cp.setTransparency(TransparencyAttrib.MAlpha)
    # Camera framings are separate authored shots; timing is 10 seconds.
    output=Path(args.output).resolve();output.parent.mkdir(parents=True,exist_ok=True)
    cmd=["ffmpeg","-y","-loglevel","error","-f","rawvideo","-pixel_format","rgb24",
        "-video_size",f"{args.width}x{args.height}","-framerate",str(args.fps),"-i","-",
        "-vf","vflip","-an","-c:v","libx264","-preset","veryfast","-crf","19",
        "-pix_fmt","yuv420p","-movflags","+faststart",str(output)]
    ff=subprocess.Popen(cmd,stdin=subprocess.PIPE)
    start=time.monotonic()
    total=10*args.fps
    try:
        for frame in range(total):
            t=frame/args.fps
            if t<3.5:
                p=ease(t/3.1)
                x=lerp(-1.48,-.58,p);y=lerp(1.75,-.15,p)
                hero.root.setPos(x,y,0);hero.root.setH(25)
                hero.pose(t,walk=min(1,t*5)*max(0,min(1,(3.1-t)*4)))
                bot.pose(t,0,0)
                cell.reparentTo(hero.torso);cell.setPos(.45,-.38,.25)
                cell.setHpr(0,0,0);cell.show();halo.hide()
                a=t/3.5
                base.camera.setPos(lerp(2.4,2.4,a),lerp(-7.7,-6.2,a),lerp(3.7,3.0,a))
                base.camera.lookAt(-.28,.25,1.10)
                caption.setText(story["captions"][0])
            elif t<7.2:
                hero.root.setPos(-.58,-.15,0);hero.root.setH(25)
                bend=ease((t-3.5)/.7)*(1-ease((t-6.1)/.8))
                reach=ease((t-3.85)/.75)*(1-ease((t-5.9)/.7))
                hero.pose(t,bend=bend,reach=reach)
                power=ease((t-5.35)/.85)
                bot.pose(t,power,0)
                cell.reparentTo(world)
                c=ease((t-4.05)/1.25)
                cell.setPos(lerp(-.15,.86,c),lerp(-.57,.02,c),lerp(1.40,.88,c)+.25*math.sin(PI*c))
                cell.setHpr(180*c,0,20*(1-c))
                if t>5.4:cell.hide()
                else:cell.show()
                if t>5.55:
                    halo.show();halo.setPos(.86,.05,1.98);halo.setScale(.7+.4*power)
                    halo.setR(t*43)
                else:halo.hide()
                base.camera.setPos(2.5,-5.5,2.75)
                base.camera.lookAt(.08,.1,1.18)
                caption.setText(story["captions"][1])
            else:
                hero.root.setPos(-.59,-.15,0);hero.root.setH(10)
                joy=ease((t-7.2)/.6)*(.85+.15*math.sin(t*6))
                hero.pose(t,cheer=joy)
                bot.pose(t,1,joy)
                cell.hide();halo.show()
                halo.setPos(.86,.03,2.06);halo.setR(t*48);halo.setScale(.85+.10*math.sin(t*5))
                p=ease((t-7.2)/2.8)
                base.camera.setPos(lerp(2.1,1.0,p),lerp(-6.0,-6.8,p),lerp(2.9,3.15,p))
                base.camera.lookAt(.1,.1,1.22)
                caption.setText(story["captions"][2])
            hero_shadow.setPos(hero.root.getX(),hero.root.getY(),.028)
            bot_shadow.setPos(bot.root.getX(),bot.root.getY(),.029)
            base.graphicsEngine.renderFrame()
            if frame==0:base.graphicsEngine.renderFrame()
            tex=base.win.getScreenshot()
            raw=bytes(tex.getRamImageAs("RGB"))
            if len(raw)!=args.width*args.height*3:
                raise RuntimeError("Renderer returned unexpected pixel count")
            if frame==0 and max(raw[::4093])-min(raw[::4093])<10:
                raise RuntimeError("Blank render: unset EGL_PLATFORM or try another graphics driver.")
            ff.stdin.write(raw)
            if frame % args.fps==0: print(f"{frame}/{total} frames — {time.monotonic()-start:.1f}s",flush=True)
    finally:
        ff.stdin.close()
        result=ff.wait()
        base.destroy()
    if result!=0:raise RuntimeError("FFmpeg failed")
    print(f"Rendered {total} frames in {time.monotonic()-start:.1f}s: {output}",flush=True)

def main():
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--story",default=str(ROOT/"story.json"))
    parser.add_argument("--output",default=str(ROOT/"output"/"lost_signal.mp4"))
    parser.add_argument("--width",type=int,default=540)
    parser.add_argument("--height",type=int,default=960)
    parser.add_argument("--fps",type=int,default=24,choices=[12,15,24,30])
    parser.add_argument("--driver",choices=["auto","headless","default"],default="auto")
    args=parser.parse_args()
    if not 64<=args.width<=2160 or not 64<=args.height<=3840:
        parser.error("Invalid resolution")
    render(args)

if __name__=="__main__":main()
