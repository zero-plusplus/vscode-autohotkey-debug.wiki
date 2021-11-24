# Categorize customary constant variables
```js
"variableCategories": [
],
```

# Categorize only built-in classes
```js
"variableCategories": [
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
"variableCategories": [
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