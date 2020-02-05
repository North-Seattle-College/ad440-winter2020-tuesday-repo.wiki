TextComponent is a child of the Wrapper component.

TextComponent changes its render view through the render props received from the parent component Wrapper.

The Wrapper component state states it can be either checked or not checked and the text is "On" or "OFF".

this.state = {
            checked: false,
            text: 'OFF' };
        }

The TextComponent received the prop "text" from the Wrapper state. If the Wrapper state is checked - TextComponent receives "ON" text prop, if the Wrapper state is not checked - the "OFF" prop will be passed to the text component.
<TextComponent text = {this.state.checked ? 'ON' : 'OFF'}/>

The Wrapper component has the change state method which will change the state from checked to not checked and then pass its state though the props to the TextComponent and to the ToggleSwitch.





