      <button onClick={this.switchNameHandler}> switch </button>
how it behaves internally.
 <button onClick={ () => this.switchNameHandler()}> switch </button>
Its an arrow function which implicitly calls the function, while declaring it as a arrow function we can add the small brackets, which should not be added, to avoid funcn execution.
We can pass args 
 <button onClick={ () => this.switchNameHandler('Pradeep')}>
but its better to use bind, because the above code seems inefficient
