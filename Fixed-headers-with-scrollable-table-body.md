These css rules should easily produce "fixed" column headers and a table body that scrolls both vertically and horizontally.

```css
.ReactTable {
  display: flex;
  flex-direction: column;
  height: 100%;
} 

.rt-table {
  flex: 1 0 auto;
}

.rt-tbody {
  height: 200px; // or %
  overflow: auto;
  flex: 100000000; // some ridiculously high flex-grow
}

.rt-tr-group {
  height: 30px;
  // or
  min-height: 30px;
}
```