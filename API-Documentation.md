# Base URLs

- GitHub Pages: `https://zyrouge.github.io/upright-quotes/api`
- Github Raw: `https://raw.githubusercontent.com/zyrouge/upright-quotes/gh-pages/api`
- JsDelivr: `https://cdn.jsdelivr.net/gh/zyrouge/upright-quotes@gh-pages/api`

# Endpoints

## Get Metadata

- Method: `GET`
- Path: `/meta.json`
- Success Response: [`IMeta`](#IMeta)

## Get Quote as JSON

- Method: `GET`
- Path: `/quotes/{index-of-quote}.json`
- Success Response: [`IQuote`](#IQuote)

## Get Quote as Image (png)

- Method: `GET`
- Path: `/quotes/{index-of-quote}.png`
- Success Response: `Image`

## Get All Quotes as JSON

- Method: `GET`
- Path: `/quotes/all.json`
- Success Response: [`IQuote[]`](#IQuote[])

# Schemas

## IMeta

```jsonc
{
    "size": "number", // Total size of quotes
    "generatedAt": "number" // Milliseconds from epoch
}
```

## IQuote

```jsonc
{
    "quote": "string",
    "author": "string",
    "color": {
        "primary": "string", // Hex code (eg. #000000)
        "contrast": "string" // Hex code (eg. #ffffff)
    }
}
```

## IQuote[]

Array of [`IQuote`](#IQuote)s.