Default ES6 feature : ******constructor(props) ******  call super(props), DO: Set up state Dont: Cause side effects
   ******getDerivedDStateFromProps(props, state)******                    DO: Sync up state Dont: send Http Requests
                            ********render()********                        Prepare & Structure your JSX code
           **********Render Child Components**********
*****Component Did Mount*****           DO: Hook which is used to make Http Request Don't: Update state(triggers re- render)