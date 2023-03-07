❗ Warning: Supplying two or more \<DragOn> with the same dragOnType and dropOnId will throw a runtime error. ❗ 

***

## Usage Example:  
```
<DropOn dragOnType="Card" :dropOnId="1"></DropOn>
```

## Definition:  
The \<DragOn> Component is a simple container, used for storing \<DragOn> Components of similar 'dragOnTypes'

## User Supplied Attributes:  
### dragOnType: (string | number) | (string | number)[]  
Default: "default"  
Identifier(s) given to <DropOn> and <DragOn> to differentiate which <DragOn> Elements are allowed to be contained within this <DropOn> element. Can be supplied with an array of dragOnTypes if the Component can store multiple DragOnTypes of components.

### dropOnId: (string | number)
(Required)
A unique identifier given to <DropOn> to differentiate containers with the same dragOnType. Required to be unique within the same dragOnType. Will throw an error at runtime if there are multiple \<DropOn> elements with the same dragOnType and dropOnId

Tip: \<DropOn>'s can have multiple dragOnTypes (supplied as array). This is useful if a specific \<DropOn> needs to be able to contain different types of \<DragOn> elements.

### Usage:  
Creates a non-styled div element meant to contain \<DragOn> Elements, you can pass class attribute to style the container.

### Implemented Example:
```
<template>
<div>
  <DropOn
    class="container"
    dropOnId="1">
    <p>I'm a "DropOn" Element</p>
  </DropOn>
</div>
</template>

<style scoped>
.container {
  display: flex; justify-content: center; align-items: center;
  height: 200px; width: 300px;
  background-color: hsl(200, 50%, 50%);
  border-radius: 1rem;
  border: 1px solid hsl(200, 10%, 10%);
}
</style>
```
![droponclasses](https://user-images.githubusercontent.com/26230822/223500192-26412635-2432-44e7-8b7b-ab5fd13c5a7c.jpg)
