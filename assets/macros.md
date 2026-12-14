<!--

author:   DART Team
email:    dart@chop.edu
version:  1.4.1
current_version_description: Add text after Overview and Feedback that invites learners to the rest of the modules
language: en
narrator: UK English Female
title: Module Macros
comment:  This is placeholder module to save macros used in other modules.

@version_history 

Previous versions: 

- [1.3.0](https://liascript.github.io/course/?https://raw.githubusercontent.com/arcus/education_modules/bbd9189b6c598c77059da184995c83b4037cbd73/_module_templates/macros.md#1) :Add module\_id to macros for creating the REDCap survey link
- [1.2.1](https://liascript.github.io/course/?https://raw.githubusercontent.com/arcus/education_modules/a9aa1b38fc51db4252c9547654d9e36dba7864e5/_module_templates/macros.md#1): make CSS come from GCS
- [1.1.0](https://liascript.github.io/course/?https://raw.githubusercontent.com/arcus/education_modules/ad25398d0eef884402cff0f0c4fb4ca360d3b8f4/_module_templates/macros.md#1): Add current\_version\_description and version\_history metadata.

@end

@overview
<div class = "overview">

## Overview
@comment

**Learning Objectives**

After completion of this module, learners will be able to:

@learning_objectives

</div>

@end

@recap

In the beginning, we stated some goals.

**Learning Objectives:**

After completion of this module, learners will be able to:

@learning_objectives

@end

icon: https://dscroft.github.io/liascript_materials/assets/logo.svg

link:  styles.css

script: https://kit.fontawesome.com/83b2343bd4.js
script:  https://code.jquery.com/jquery-3.6.0.slim.min.js

@hidecode
<script>
document.querySelectorAll('.lia-accordion__item').forEach((item) => {
    const h3 = item.querySelector('h3.lia-accordion__headline');
    if(h3 && h3.textContent.trim().toLowerCase() === @0) {
        item.style.display = 'none';
    }
    console.log(h3);
});
</script>
@end

@headlesscode
<script>
document.querySelectorAll('.lia-accordion__item').forEach((item) => {
    const h3 = item.querySelector('h3.lia-accordion__headline');
    const label = item.querySelector('label.lia-accordion__header');
    
    if(label && h3 && h3.textContent.trim().toLowerCase() === @0) {
        label.style.display = 'none';
        return;
    }
});
</script>
@end

@nocontent: *No content on this page.*

@boxheader: <b style="color: rgb(var(--color-highlight));">@0</b><br>

@sectiontoc
<script run-once>
    let level = `@0`.trim() ? Number.parseInt(`@0`, 10) : 1;
    let current = document.getElementById("focusedToc");
    let elements = document.querySelectorAll('.lia-toc__link');
    let section = [];
    let contains = false;

    for (let element of elements) 
    {
        // reset the list of sections
        if (element.classList.contains('lia-toc__link--is-lvl-'+level))
        {
            // but if this was the section that contains the current element, we are done
            if (contains) break;
            section = [];
        }
        else if (element.classList.contains('lia-toc__link--is-lvl-'+(level+1)))
            section.push( [ 0, element ] );
        else if (element.classList.contains('lia-toc__link--is-lvl-'+(level+2)))
            section.push( [ 1, element ] );

        if ( element === current )
            contains = true;
    }

    let md = "LIASCRIPT: \n";
    for (let [lvl, element] of section)
        md += "  ".repeat(lvl) + "- [" + element.textContent + "](" + element.getAttribute('href') + ")\n\n";
    md
</script>
@end

@addcppmain
```cpp -main.cpp
#include <iostream>
int main() { 
  #include "visible.h"
}
```
@LIA.eval(`["visible.h", "main.cpp"]`, `g++ main.cpp`, `./a.out`)
@hidecode("main.cpp")
@end

@addcppmain1
```cpp -main.cpp
#include <iostream>
#include <@0>
int main() { 
  #include "visible.h"
}
```
@LIA.eval(`["visible.h", "main.cpp"]`, `g++ main.cpp`, `./a.out`)
@hidecode("main.cpp")
@end

@addcppmain2
```cpp -main.cpp
#include <iostream>
#include <@0>
#include <@1>
int main() { 
  #include "visible.h"
}
```
@LIA.eval(`["visible.h", "main.cpp"]`, `g++ main.cpp`, `./a.out`)
@hidecode("main.cpp")
@end

-->

# Module Macros

@overview

## Feedback

@feedback