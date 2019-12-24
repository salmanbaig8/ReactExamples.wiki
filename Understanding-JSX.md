Creating a react Element
React.createElement(div,null, ...)
1st param Html element-> element we want to render to DOM(we can have our own), 2nd Js Object(optional), 3 infinite params
Js Object example : {className: 'App'}

JSX code
/*return (
      <div className="App">
        
      <h1>Welcome to React</h1>
        
      </div>
    );*/
Alternate:
    return React.createElement('div', {className: 'App'}, React.createElement('h1', null,  'Hi, I\'m a React App !!!'));
Why not class instead of className : class reserved to js, so redefining.
<div> .. tags are not same as html tags being processed internally by react to work according to react processing