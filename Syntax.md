Source code of geological columnar section consits of three blocks: `@VAR`, `@FIG` and `@TXT`.  
All descriptions should be put between relating blocks. These blocks must be escaped with `#` as follows:

    #@VAR
    ...
    #@VAR
    #@FIG
    #...
    #@FIG
    #TXT
    #...
    #TXT

## 1. Block: `@VAR`
Tcl variables in namespace `::gCS` are declared in this block.  
Title, size of figure, names of strata etc. are declared here.  

- `variable _SIZE {width height};`  
  size of a canvas element in generated HTML file.
  - `width`: width of canvas element in pixels
  - `height`: height of canvas element in pixels  

- `variable _FONT {CSS_font_value};`  
  font value described in CSS font value.  

- `variable; _TITLE {title_text};`  
  a title name of using data.  

## 2. Block: `@FIG`
All descriptions in this block must be escaped with `#`.  
A columnar section is described using declared names of strata between `@VAR`.  

## 3. Block: `@TXT`
All descriptions in this block must be escaped with `#`.  
All descriptions in this block are regarded as additional information.  