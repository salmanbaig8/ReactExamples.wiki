
 {   this.state.showPersons === true ? React.CreateElement (implicitly)
        <div>
        <Person 
        name={this.state.persons[0].name} 
        age={this.state.persons[0].age} />
        <Person 
        name={this.state.persons[1].name} 
        age={this.state.persons[1].age} 
        change={this.changeNameHandler}/>
        <Person 
        name={this.state.persons[2].name} 
        age={this.state.persons[2].age}
        click = {this.switchNameHandler.bind(this, 'paps')} > Our Hobbies: Table Tennis </Person>
      </div> : null
      }