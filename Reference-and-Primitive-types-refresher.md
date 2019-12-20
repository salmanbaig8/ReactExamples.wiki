const person = {
name: 'salman'
};
const secondPerson =  person;
console.log(secondPerson); -> [object Object]{
name: "salman"
}

change to
person.name = 'manu';
console.log(secondPerson); -> [object Object]{
name: "manu"}
inference no object is created only pointer is changing

how to avoid spread operator
const secondPerson = {
...person
};
console.log(secondPerson); -> [object Object]{
name: "salman"
}


