source code examples for geological columnar section
## Smoothing the columnar section by [Source code example_1](https://github.com/YujiSODE/gCS/wiki/Source-code-example_1) with image texture
**code sample on Gist**  
- [columnar section](https://gist.github.com/YujiSODE/8103eee65961987d18d349c1514bc915)
- [legend](https://gist.github.com/YujiSODE/a7e83cc798ad2ac19bd0273caed16b27)
- Texture images: [altSandSMudS_tex.png](https://user-images.githubusercontent.com/19919184/32684837-ae67eda8-c6cb-11e7-99e5-381e5b0f5f2d.png); [conglomerate_tex.png](https://user-images.githubusercontent.com/19919184/32684866-03839d46-c6cc-11e7-8d3a-7fa22134bba5.png); [muddySandS_tex.png](https://user-images.githubusercontent.com/19919184/32684897-4dabf4d6-c6cc-11e7-939d-e2508a0fbf9c.png); [sandstone_tex.png](https://user-images.githubusercontent.com/19919184/32684942-92e00de4-c6cc-11e7-958d-c87e54695ac7.png)

## Source code example for a columnar section with image texture
```Tcl
#gCS_sampleTexSmooth.tcl
#@VAR
namespace eval ::gCS {
	#variable _SIZE {width height};
	variable _SIZE {250 314};
	#
	#variable _FONT {CSS_font_value};
	variable _FONT {1em Times New Roman};
	#
	#variable; _TITLE {title_text};
	variable _TITLE {Southern part of Shiroyama Park Ehime TexSmooth};
	#
	#variable _SCALE {scaleLabel width height};
	variable _SCALE {10m 10 50};
	#
	#===============================================
	#variable stratumName {standardWidth color|filePath};
	variable muddy_sandS {20 muddySandS_tex.png};
	variable alt_sandS_mudS {40 altSandSMudS_tex.png};
	variable sandS {60 sandstone_tex.png};
	variable conglomerate {100 conglomerate_tex.png};
};
#@VAR
#stratumName:dy ?dx1 dx2?:text??;
#"---" indicates no data over given thickness
#@FIG
#sandS:7.5 0 0;
#---:59 0 0:No data;
#muddy_sandS:24 0 0;
#muddy_sandS:15 10 0;
#sandS:20 0 0;
#alt_sandS_mudS:15 0 10;
#alt_sandS_mudS:97.5 0 0;
#alt_sandS_mudS:14 10 0;
#sandS:56.5 0 0;
#conglomerate:2.5 0 0:Base conglomerate;
#@FIG
#@TXT
#General columnar section of the Southern part of Shiroyama Park, Ehime prefecture, Japan.
#This columnar section is based on the route columnar sections by Sode (2008-10-28 to 2009-01-04).
#@TXT
```
## Result
![result4_columnarsection](https://user-images.githubusercontent.com/19919184/32685174-69cd617e-c6cf-11e7-9da8-00d7f6b2bdfa.png)
![result4_legend](https://user-images.githubusercontent.com/19919184/32685186-ae13596a-c6cf-11e7-8a5d-763d065d96e8.png)