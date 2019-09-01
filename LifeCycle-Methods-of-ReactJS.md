http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/

Mounting ::
1) Constructor is called
2) Rendrer method is called
3) React mounts the DOM having components and state
4) ComponentDidMount is called : This is majorly used for giving any API call at the start of the component mount. The reason is we are doing here because we want our base component with bare minimum stuff to be loaded before making any API call.

Updating ::
1) React does not Mount the DOM again. Instead, it selectively updates the components if there is any change in props, state or it is a force update.
2) If there is any update Render() method is called.
3) Then react updates the DOM
4) componentDidUpdate() method is called
VERY IMPORTANT ::
5) shouldComponentUpdate() this method sits between new props, state change or forceupdate() it tells weather or not the other lifecycle methods should be called in case of update like renderer() , update DOM, componentDidUpdate.

shouldComponentUpdate(nextProps,nextState) {
return true;
// return nextProps.text !== this.props.text;
}

Note : Advantage of lifecycle component is to improve the performance and allow us to know when we should do what with the components.

Unmounting ::
1) Before react unmount the component in the DOM. We may need to perform certain actions then we can perform these in functions componentWillUnmount() . This will be called just before unmounting of the component. 

If post unmounting the component, we bring that component back then again the Mounting lifecycle methods will be called. That means this component has to go thru mounting process.