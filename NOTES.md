---

## Google Sheets - Setup (ToDos)

* [x] change Datatypes in Script


---

## ToDo

* [x] change project structure
* [x] change Datatypes
* [x] Navigation
* [ ] make MainScreen beautiful
    * [x] improve Topbar:
        * [x] search icon need a field beside it
        * [x] topbar is too thick
        * [x] think about title of topbar or make no title at all?
        * [x] placement of Elements is all over the place
    * [x] cards need darker font
    * [ ] picture in recipe card -----> generate just a pack of symbols
    * [ ] delete/less information in card
    * [ ] own button design
    * [ ] Loading Kringel Schnecke
* [ ] Search Functionality
* [ ] RecipeDetails Screen
* [ ] make AddRecipeScreen beautiful
* [ ] Unit Tests
* [x] ViewModel + add recipe
* [ ] ViewModel -> updateRecipes (is this even needed?)
* [ ] recipeID ViewModel + logic
* [ ] Back Buttons -> BackStack.pop
* [ ] update HowToUse

---


## Google Sheets - Recommended Table Layout

**Sheet "recipes":**

| ID | title | description | ingredients | steps | tags | created_at | updated_at |
| -- | ----- | ----------- | ----------- | ----- | ---- | ---------- | ---------- |

* `ID`: Unique ID (UUID or incremental)
* `ingredients`: JSON-Array
* `steps`: JSON-Array
* `tags`: Comma-separated
* `created_at` / `updated_at`: ISO 8601

--> TODO: decide if I want this kind of layout
---

## used Tutorials

https://www.youtube.com/watch?v=0bZDPsaB7GY&list


---
## Nice-to-Know

* HttpRoute contains only the Google Apps Script URL
* works in emulator
* loading needed, otherwise apps crashes //TODO: Why this?

fixed bugs:
* HTTP response body being consumed twice
* no NULL handling/ignoring - fix:
  install(ContentNegotiation) {
  json(Json {
  explicitNulls = false })
  }