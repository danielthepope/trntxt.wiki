Development of trntxt happens mostly during hack nights run by [CodeHub Bristol](http://www.meetup.com/CodeHub-Bristol/). They occur every other Tuesday.

I'll try and keep this page updated with stuff I plan on doing. *Try* being the important word there - I'll probably forget about it next time.

Anyway, here are my plans for these evenings:

## 18/08/2015

- [ ] Redo the layout of the routes in Jade. They can be much prettier and in fewer lines if you look at the [Jade reference](http://jade-lang.com/reference/)
- [ ] Add 'Did you mean?' results [#23](https://github.com/danielthepope/trntxt/issues/23)

## ~~21/07/2015~~

- [x] Have a look at the [csv-string](https://libraries.io/npm/csv-string) library to load the stations synchronously using fs.readFileSync() and sending the output to csv-string. Make sure this library can deal with commas inside quotes (*might want to add a test to verify this*).

> `"Heathrow Airport Terminals 1, 2 and 3",HXX` should become `{"stationName":"Heathrow Airport Terminals 1, 2 and 3","stationCode":"HXX"}`

- [x] Set up Travis Git Hook with Gitter
- [x] Use Jade to render the routes ([#20](https://github.com/danielthepope/trntxt/issues/20)) *Finished after the evening*

## ~~07/07/2015~~

- [x] When no services are returned, explain that buses and composite routes aren't supported yet, rather than just saying "No services found"
- [x] Set up a test framework
- [x] Sort out the 'undefined' arrival time ([#15](https://github.com/danielthepope/trntxt/issues/15))
- [ ] Start looking at using Jade to render the routes ([#20](https://github.com/danielthepope/trntxt/issues/20))