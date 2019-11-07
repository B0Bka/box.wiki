```
array_map(function ($item){
            return [
                $item['file'],
                $item['line'],
                $item['class'],
                $item['function'],
            ];
        }, debug_backtrace())
```