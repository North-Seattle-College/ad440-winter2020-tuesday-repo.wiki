Utilizes the table using react-table library.

Required before use:
- install react-table using `npm install react-table`
- install styled components using `npm install --save styled-components`

Documentation for the react-table - https://www.npmjs.com/package/react-table

To import React Table:

import {
  useTable,
  useGroupBy,
  useFilters,
  useSortBy,
  useExpanded,
  usePagination,
  ...
} from 'react-table'

At the heart of every React Table is the useTable hook and the table instance object that it returns. This instance object contains everything you'll ever need to build a table and interact with its state. This includes, but is not limited to:

Columns
Materialized Data
Sorting
Filtering
Grouping
Pagination
Expanded State

