deletePersonHandler = (personIndex) => {
//const persons = this.state.persons.slice();
const persons = [...this.state.persons]; // spread operator alternate for above
persons.splice(personIndex, 1);
this.setState({persons: persons});
}