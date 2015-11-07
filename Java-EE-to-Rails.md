Rails and Java web applications pretty much do the same exact thing, just differently. The following is a list of Java concepts and their equivalent Rails concepts. The descriptions are written assuming you are going from Java to Rails.

### Core Concepts
Java | Rails | Description  
:-------- | :----- | :--------
JPA | ActiveRecord | `ActiveRecord` is Rails' ORM.
Entity | ActiveRecord Model | an `ActiveRecord` model is like your entity, except instead of using EntityManager for persistence, it has the persistence methods in it.
@ManyToMany / @ManyToOne / etc. | ActiveRecord | You can define relationships with methods such as `belongs_to(:user)` or `has_many(:events)` inside the ActiveRecord object.
@id, @timestamp, fields | None | Rails does not require fields to be defined in the object. Fields are defined in the database migrations.
JPA Schema Auto-Update | Migration | You can create a migration using `rails g migration name_of_migration`. A migration is basically a database change - adding fields, creating a table, etc. that changes schema. You create the migration, then run `rake db:migrate` to run it against the database. There is no auto-updating schema.
EntityManager | ActiveRecord | `ActiveRecord` model objects have persistence methods in them such as `save`, `create`, `destroy`, `update`, etc.
HQL/JPQL | ActiveRecord | `ActiveRecord` has built-in query methods such as `all` or `where` that accepts string queries eg. `where('id=?', 2)` or object hashes `where({name: 'Joseph'})`.
DAO | ActiveRecord (Scope) | `ActiveRecord` model objects have built-in query methods such as `all` or `where`. You can create `scopes` that allow chaining of these queries, along with predefined combinations, to create your DAO methods.
Endpoint/ServiceImpl | Controller | Rails `Controller` are the methods that are accessible via REST HTTP calls.
Path | Route | In Rails, routes are defined in a `routes.rb` file and not on the endpoint or method. There's also a distinction between `member` routes, which are routes for a specific object (eg. `potato.com/spuds/2/peel`) versus `collection` routes, which are routes on a type of object (eg. `potato.com/spuds/delete_all`). This distinction is primarily used to build the correct route/path urls.
@PathParam / @QueryParam | None | Rails does not need to predefine variables for paths. All parameters, (including path, query, and body) are accessible via the request-scoped `params` object.
Manager/EJB | None | Rails does not have a manager layer. Transaction boundaries can be manually defined similar to `UTX`. The only rollback that occurs is within a single `ActiveRecord` method.
DTO | Serializer | You can define combinations of fields to return by creating an ActiveRecordSerializer for it.
JSP/Java Server Pages | ERB/Embedded Ruby | Basically the same thing, except with Ruby instead of Java.
Dependency Management (eg. Maven, Gradle) | Gems | Rails dependencies come in gems - just list the gem inside your project's `Gemfile`and do `bundle install`.
Builds | None | Ruby is interpreted, so changes are visible immediately unless done in an initialization file.
Deployment | Mina | We use Mina to deploy the rails project.
WebContent | Public | Exposed files are visible in the `public` directory of your Rails application.
.config/.cfg | config/environment variables | Configuration is done in environment variables or in configuration initializers found in the `config` folder.
WebSphere/TomEE/etc. | Multiple | There are multiple web servers and application servers available for Rails.


### Other
Java | Rails | Description  
:-------- | :----- | :--------
JSR-303 Validation / Roll-Your-Own Validation | Built-in | Rails has built in validation hooks you can add to the `ActiveRecord` object, such as `validates :location_name, length: {maximum: 100}`.
Roll-Your-Own Authentication | Devise | Devise is a 3rd-party gem that handles client to server authentication challenges. It's fairly straightforward to use.
Roll-Your-Own Authorization | CanCan | CanCan is a 3rd-party library that handles server-side authorization to objects. It's super cool.
Boilerplate Manager Methods | Callbacks | You can specify methods to run during different points of an `ActiveRecord` object or `Controller` action lifecycle using methods like `before_action :method_name`.