_[[std:|std]]:[[std.permissions|std.permissions]].CheckPermission_
##### Function CheckPermission:[[monkey:monkey.types.Int|Int]]( permission:[[monkey:monkey.types.String|String]] )
Check an android permission.

This function is only available on android.

Returns 1 if the given permission has been granted to the app, else 0.

The permission string should be in android manifest form, eg: "android.permission.READ\_EXTERNAL\_STORAGE".
