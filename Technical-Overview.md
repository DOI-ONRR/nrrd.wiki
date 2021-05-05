# Description
This document provides a high level overview of the various technologies we use to implement our solution for the revenue data site.

# Architecture
We use [JAMstack](https://jamstack.org/what-is-jamstack/) as our architectural design framework. This provide us the ability to use a very modular approach to achieving some of our design goals such as:
* Easily update content
* Security
* Performance

## Frontend Overview
* [Reactjs](https://reactjs.org/) - Client side state management
* [D3js](https://d3js.org/) - Assist in data visualizations
* [MaterialUI](https://material-ui.com/) - Base component library
* [Apollo Client](https://www.apollographql.com/docs/react/) - Connect to our backend graphql server

## API/Backend Overview
* [Hasura](https://hasura.io/) - Graphql Server/API
* [PostgresSql](https://www.postgresql.org/) - Database
* [Cloud.gov](https://cloud.gov/) - Hosting solution

## Testing Overview
* Previews - User Acceptance testing, each code branch has a preview site generated
* [ESLint](https://eslint.org/) - Code syntax and formatting
* [Jest](https://jestjs.io/en/) - Javascript Testing Framework
* [react-testing-library](https://testing-library.com/docs/intro) - Integration, Unit testing
* [puppeteer](https://github.com/puppeteer/puppeteer) - End to End testing
* [lighthouse](https://github.com/GoogleChrome/lighthouse) - Performance and Accessibility testing
