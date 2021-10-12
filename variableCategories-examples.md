# Categorize customary constant variables
```js
"variablesCategories": [
    "label": "Constant",
    "source": "Global",
    "matchers": [
        {
          "pattern": "^[A-Z_]+$",
          "ignorecase": false,
        }
    ],
],
```

# Categorize only built-in classes
```js
"variablesCategories": [
    {
        "label": "Built-in Classes",
        "source": "Global",
        "matchers": [
            {
                "className": "class",
                "builtin": true,
            },
        ],
    },
],
```

# [v2] Categorize only built-in global functions
```js
"variablesCategories": [
    {
        "label": "Built-in Func",
        "source": "Global",
        "matchers": [
            {
                "className": "Func",
                "builtin": true,
            },
        ],
    },
],
```