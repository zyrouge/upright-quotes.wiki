# Adding your own/favourite quote

## Prerequisites

> Note: You need [Node.js](https://nodejs.org/) and [Yarn](https://yarnpkg.com/) to do this.

1. You need [Git](https://git-scm.org/) and a [GitHub Account](https://github.com/) installed for this.

2. Clone this [repository](https://github.com/zyrouge/upright-quotes).

```bash
git clone https://github.com/zyrouge/upright-quotes.git
```

3. Use any methods below.

## By editing `quotes.json`

1. Go to `backend/data` directory.

2. Open `quotes.json` in a file editor.

3. Add your own quote. Check out more about json [here](https://www.json.org/json-en.html).

## Using the in-built `add-quote` command

1. Install the dependencies.

```bash
cd backend        # Go to backend folder
yarn              # Install dependencies
```

2. Run `add-quote` command.

```bash
yarn add-quote
```

3. Fill in the details.

# Modifying the backend or frontend code

This can be done by the traditional method of installing dependencies, modifying code, testing it and opening a pull request.