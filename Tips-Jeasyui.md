Collection to Json Array

```
   $users = DB::table('view_user_combobox')->paginate(10);
      //  dd($users->toArray());
        return response()->json($users->values()->all());
```