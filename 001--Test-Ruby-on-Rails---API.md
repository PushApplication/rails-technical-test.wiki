Test Ruby on Rails - API
===
###Exercice 01
Create an instance method `Array#my_map`. This method has to copy the behavior of the original `Array#map` method.
See ruby [documentation](http://ruby-doc.org/core-2.2.0/Array.html#method-i-map) for further information.

####Examples 

```ruby
a = [1, 2, 3, 4]

a.my_map do |x|
  x + 1
end

#=> [2, 3, 4, 5]
```
```ruby
a = [1, 2, 3, 4]

a.my_map(&:to_s)

#=> ["1", "2", "3", "4"]
```

###Exercice 02

Create a new Rails 4 app. The purpose of this exercice is to test your aptitude to expose an API for mobile apps.<br/>

Create the following routes: 

- `/:owner_name/articles`  => this route should return all articles that belongs to the `:owner_name` in JSON format

- `/:articles/:id`  => this route should return a specific article (based on the `:id`) in JSON format

- `/owners`  => this route should return all `owners`  in JSON format

- `/:owner_name`  => this route should return a specific owner  in JSON format


####Example response
```http
GET /matz/articles
```
```json
{"owner_name": "matz", "articles": [{"id":"1", "name":"iPhone 12SC Plus", "price":"42000$", "description":"this is a revolution"}, {...}]}
```

--
```http
GET /articles/:id
```
```json
{"owner_name":"matz", "id":"12312", "name":"something", "price":"30$", "description":"something"}
```
--
```http
GET /owners
```
```json
{"owners": [{"name":"matz"}, {...}]}
```
--
```http
GET /matz
```
```json
{"owner_name":"matz"}
```

> /!\ Add some seeds for testing
