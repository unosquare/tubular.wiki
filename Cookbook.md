Discover some code snippets and tips to use with Tubular.

## Add Empty grid placeholder

If you want to add a placeholder when the _tbGrid_ is empty you can add this row in your _tbRowset_

```html
<tb-row-template ng-show="$parent.$component.isEmpty">
    <tb-cell-template class="bg-warning" colspan="{{$component.visibleColumns()}}">
        <b>No records found</b>
    </tb-cell-template>
</tb-row-template>
```

This template used to be _tbEmptyGrid_ but It was removed in order to reduce Tubular footprint.

## Add Grouped row

Previous to add this markup you need to setup your rowset with grouping like this:

```html
<tb-row-set ng-repeat="(groupKey, rowGroup) in $parent.$component.rows | groupBy: $parent.$component.groupBy">
```

The groupBy filter is using [a8m/angular-filter](https://github.com/a8m/angular-filter). Inside the _tbRowSet_ you can add your group row band.

```html
<tb-row-template>
    <tb-cell-template class="bg-info" colspan="{{$component.visibleColumns()}}">
        {{groupKey}} - Count {{rowGroup.length}}
    </tb-cell-template>
</tb-row-template>
```

## Use HTTP Cache

Tubular prior v1.0.4 contain a HTTP Cache enabled by default, by user's suggestion this behaviour change. If you want to setup the cache on, include the following Angular's run block in your initial module

```javascript
run([
        'tubularHttp', function (tubularHttp) {
            tubularHttp.useCache = true;
        }
    ]);
```