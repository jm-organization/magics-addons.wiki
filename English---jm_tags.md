****JavaScript [Addon](https://github.com/Magicfar4/magics-addons/blob/master/jm_tags.js) for your project (****_require jQuery!_****)****
***
This pakage contains object with 3 methods: 
1. [attributes](#attributes-object-object)
1. [content](#content-object-object)
1. [tag](#tag-object-object)
***

**attributes (**_Object $object_**)**;
---
![attributes](https://image.prntscr.com/image/MEKoHXuASn6D9QCp7t02nA.png "Code func attributes()")
---
Function returned attribites kit. It can be inserted into any of the tags so as not to register inline. 
To output the attributes you just need to describe the code:

* [REQUIRE PARAMS]: attributes: { _key:_ __value__} WHERE _key_ - attr name

````````
$(selector).append("<span"+tags.attributes({attributes: {id: 'id', class: 'class'}})+"></span>");
````````
**Output:** ``<span id="id" class="class"></span>`` 

***

**content (**_Object $object_**)**;
---
![content](https://image.prntscr.com/image/kA-KlA9NSuK9ACRjud9pVA.png "Code func content()")
---
function returned tag content.

* [REQUIRE PARAMS]: tagContent: __value__

````````
$(selector).append("<span"+tags.attributes({attributes: {id: 'id', class: 'class'}})+">"+tags.content({tagContent: ' test '})+"</span>");
````````
**Output:** ``<span id="id" class="class"> test </span>``

**tag (**_Object $object_**)**;
---
![tag](https://image.prntscr.com/image/qouZCMubQ2yPpS-D419DBw.png "Code func tag()")
---
Function returned prepared tag with attributes ad contentd if it will be indicated.

* [REQUIRE PARAMS]: tag: __value__
* [support params]: tagContent: __value__
* [support params]: attributes: {_key:_ __value__}

````````
$(selector).append(tags.tag({
    tag: 'span',
    attributes: { id: 'id', class: 'class' },
    tagContent: ' test '
}));
````````
**Output:** ``<span id="id" class="class"> test </span>``
