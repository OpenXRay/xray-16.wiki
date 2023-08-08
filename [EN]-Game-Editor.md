Currently, we are developing and expanding the Game Editor functionality.
Read further and stay tuned!

## How to open the editor
By default, you can open the editor by pressing F10 key. <br>
You can change it to any other key using console command `bind editor k<your key>` e.g.
```
bind editor kF11
```

## Tools
In the main menu bar in the upper corner select Tools menu.
There you will find some handy and useful tools:
* [Weather editor](#weather-editor)
* [UI Debugger](#ui-debugger)

### Weather editor
<details>
  <summary>Figure 1. Weather editor</summary>
  <img src="https://github.com/OpenXRay/xray-16/assets/2989212/5eefee50-3d2d-4007-be4b-3dcdcfea3db5"/>
</details>

### UI Debugger
The interface is pretty simple. Make sure to expand the window as currently it's very small at first open.

In the left area called Tree you will see the entire UI structure will all parents and children.
You can select the element by a left click, use double click to see the children of the element.
Left click on an element that is already selected to unselect it.
You can also enable Draw rects option to see the elements borders.

<details>
  <summary>Figure 2. UI Debugger initial look</summary>
  <img src="https://github.com/OpenXRay/xray-16/assets/2989212/45fd0f85-2283-4abf-a642-137b2401996e"/>
</details>

When you have selected an item, you will see the properties of the element in the right area called Current element properties.
Now you can play with them and adjust. Some properties cannot be changed, however, because they are technical and should be changed in the code by a developer.

<details>
  <summary>Figure 3. UI Debugger with selected element and it's properties</summary>
  <img src="https://github.com/OpenXRay/xray-16/assets/2989212/1df51142-f3a1-4b56-8857-c46ef2a500a6"/>
</details>
