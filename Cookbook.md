Discover some code snippets and tips to use with Tubular.

## Add Empty grid placeholder

If you want to add a placeholder when the _tbGrid_ is empty you can add this row in your _tbRowset_

```html
<tr ng-show="$parent.$component.isEmpty">
    <td class="bg-warning" colspan="{{$parent.$component.visibleColumns()}}"><b>No records found</b></td>
</tr>
```