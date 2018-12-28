Welcome to the Books.Service.Transaction wiki!

# Notes
## Plane notes: CLT -> PDX
The implementation of docker-compose is incomplete - CouchDB often has an issue on startup and needs to re-run
The instance of CouchDB that's on my local isn't really ready to roll. It doesn't have any dbs or data. I need to resolve the pattern for how the application will handle this overall. The idea is:
	* Each "user account" gets their own db. This is to avoid any cross polination since each user should have *ZERO* access to another users transactions. CouchDB seems happy to support this paradiam.
	* At the time of "account" creation, the db should be created and somehow associated to the user. This is a pretty large question of how to do it, and it's not something that the Transaction microservce should worry about, it should just get the db in question and go.
	* I'm still not sure if I want to use the Cloudant package for CouchDB. Because the couch docs rely heavily on HTTP calls, it wouldn't be too bad to just implement my own, but it would probably be a little redudant (w.r.t. Cloudant). For now it's probably best to use Cloudant unless there is a concrete reason to roll my own.

## Actions
1. Resolve how the Transaction service expects to retrieve user information. This should be something abstract for now that will be fleshed out more with the authentication microservice. The real requirement here is that a database key is passed into the Transaction service ("which db should I use?")
