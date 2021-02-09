Alhena is a single cell DNA (scDNA) QC dashboard.

This wiki describes the entire stack used for the dashboard:
- Alhena react layer (https://github.com/shahcompbio/alhena)
- Alhena graphQL layer (https://github.com/shahcompbio/alhena-graphql)
- Elasticsearch DB + related loaders (https://github.com/shahcompbio/alhena-loader)

## Features

* Compatible with CSV output from [single cell pipeline](https://github.com/shahcompbio/single_cell_pipeline).
* Dashboards with copy number heatmap, scatterplot, violin plot, chip heatmap, and gc bias line plot
* Realtime interactivity with filters and plot linking
* Organize dashboards into views that can be assigned to particular users

## Assumptions

- User access through computer (no mobile support)
- Minimum screen size is 1280 x 800

## Technology

- [React](https://reactjs.org)
  - [d3](https://d3js.org/)
  - [React Router](https://reacttraining.com/react-router/)
  - [Material-UI](https://material-ui.com/)
  - [Apollo (Client)](https://www.apollographql.com/)
- [GraphQL](https://graphql.org/)
  - [Apollo](https://www.apollographql.com/)
- [Elasticsearch](https://www.elastic.co/products/elasticsearch)
