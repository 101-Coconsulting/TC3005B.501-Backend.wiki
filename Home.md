Welcome to the TC3005B.501-Backend wiki!

The purpose of this wiki is to detail the Backend API and Databases related to
the project. For information related to the entirety of the project, refer to
[the main repository's wiki](https://github.com/101-Coconsulting/TC3005B.501/wiki),
which is meant to be more user-friendly. The purpose of this wiki is to be more
technical and to include the implementation details of the public API available
to [the project's frontend module](https://github.com/101-Coconsulting/TC3005B.501-Frontend)
for the whole web application to function.

However the point of splitting both modules into separate repositories was for
modularity purposes. Hence a different frontend could be integrated with this
backend, and the purpose is to document the available endpoints as part of the
public API to keep in mind when consuming this backend, as well as provide an
understanding of what the underlying database structure and rationale is.

## Tooling

- API: [`node.js`](https://nodejs.org/en)
- DB: [`mariadb`](https://mariadb.com/)

## Wiki Structure

This wiki is structured according to the same way that the API is structured, and
that is according to the various roles' required endpoints. Hence the endpoints
listed under _User_ are meant for all users in general, and the ones under
_Applicant_ are instead meant only for Applicant role users.

There is a separate page for the database to explain the structure of the database
itself and how different tables are related.
