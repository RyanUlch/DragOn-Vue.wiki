## Usage Example:  
```
<DragOn
  :dragOnInfo="{
    dragOnType: "Card",
    dragOnId: 1,
    dropOnId: 0,
    dropOnHandler: (...args)=>{}
  }"
></DragOn>
```

## Definition:  
\<DragOn> is a reusable component that handles the dragging of children on the screen, as well as checking if it can be dropped into a specific \<DropOn> element (if certain attributes supplied).

## User Supplied Attributes:  

### dragOnInfo: 
```
{ dragOnType: number | string;
  dragOnId: number | string | undefined;
  dropOnId: number | string;  
  dropOnHandler: undefined | (
    dropOnType: number | string,
    dragOnId: number,
    droppedIntoId: number | string,
    droppedFromId: number | string,
  ) => boolean;
```
Default = undefined  

dragOnInfo is not required to create a \<DragOn> Element, it is however the only attribute needed in order to allow for dragging and dropping into \<DropOn> Elements functionality.  
- dragOnType: The identifier of what \<DropOn> elements this instance can be dropped on.  
- dropOnId: The identifier of what specific \<DropOn> element this instance should start on  
- dragOnId: The identifier to this instance of \<DragOn>. Only required if handling the moving logic yourself with the dropOnHandler.  
- dropOnHandler: Callback function for handling moving \<DragOn> elements manually. DragOn-Vue handles rendering \<DragOn> elements in the background, if you have a use-case outside of this, you  will need to create and handle state yourself.

### offset: [string, string] | undefined  
Default = undefined  
Can supply any valid CSS unit (px, rem, vh, etc.) to change the initial position of the \<DragOn> Elements
Example:
```
<DragOn 
  v-for="dragElement, index in dragOnContainer" :key="dragElement.dragOnId"
  :offset="["0px", `${index * 25}px`>
</DragOn>
```

### bounds: undefined | {top: number | undefined, right: number | undefined, bottom: number | undefined, left: number | undefined}  
Default = undefined  
The bounds of the current instance of \<DragOn> element. Based in pixels, it is the limiter for where the element can be dragged. These values are based on the size of the window. For example a bounds of {top: 0} will stop the element being dragged past the top of the screen. If you need to bound the element to a specific area, right now you need calculate and supply the locations of the bounding element yourself.

Note: \<DragOn> Elements can be initialized outside of their bounds. If dragged, it will pop into the bounds once the pointer moves into that area. Try to make sure that the initial location of the element is already in the bounds to prevent this "popping"

### preventX: boolean, preventY: boolean  
Default = false  
Both preventX and preventY can be supplied to disallow movement on a certain axis.  
Note: If you want to prevent all movement of an element dynamically, use the disabled attribute.  

### hoverClass: undefined | string  
Default = undefined  
If \<DragOn> is supplied with the dragInfo attribute, it will automatically check if it is being dragged over a valid \<DropOn> element. If provided, hoverClass will be applied to this instance while hovering over a valid \<DropOn> element.  
Example:  
```
<template>
  ...
  <DragOn hoverClass="glow"></DragOn>
  ...
</template>
<style scoped>
  ...
  .glow {
    box-shadow: 5px 5px 10px hsl(200, 50%, 50%);
  }
</style>
```

### canBeDropped: undefined | (dragOnType: number | string, dragOnId: number | string) => boolean  
Default = undefined  
By providing a callback for canBeDropped, you can check the validity of the attempted drop. Meant for when there is more logic to determine a valid drop outside of if the container has the same dragOnType. Example: a solitaire game will need to check if the card being dropped on a stack complies with the games rules. If callback returns false, the \<DragOn> element will be returned to it's initial position. If the callback returns true, the drop will be executed like normal.  

### disabled: boolean  
Default = false  
If true, the \<DragOn> element will not be able to be moved (:hover and :active psuedoselectors will still trigger). It will also add a "disabled" class which if supplied on the parent's \<style scoped> will be implemented.  


## Usage:  

## Implemented Example:
```

```
!
