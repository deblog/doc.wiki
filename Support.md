## Support



### Setting Eslint 

**.eslintrc.json**

```json
{
  "extends": ["airbnb-base", "plugin:prettier/recommended"],
  "plugins": ["prettier"],
  "rules": {
    "prettier/prettier": "error",
    "no-var": "warn",
    "no-unused-vars": "off",
    "prefer-const": "off"
  }
}
```



### Setting Eslint Ignore

**eslintignore**

```
dist
node_modules
```



### Setting TDD Jest

**jest.config.js**

```js
module.exports = {
  moduleFileExtensions: ["js", "json", "jsx", "ts", "tsx", "json"],
  transform: {
    "^.+\\.(js|jsx)?$": "babel-jest",
  },
  testEnvironment: "jsdom",
  moduleNameMapper: {
    "^@/(.*)$": "<rootDir>/$1",
    // 'src/(.+)$/': '<rootDir>/src/$1',
    // 'src/': '<rootDir>/src/$1',
  },
  testMatch: [
    "<rootDir>/**/*.test.(js|jsx|ts|tsx)",
    "<rootDir>/(tests/unit/**/*.spec.(js|jsx|ts|tsx)|**/__tests__/*.(js|jsx|ts|tsx))",
  ],

  transformIgnorePatterns: ["<rootDir>/node_modules/"],
};
```



### Setting Prettier

**.prettierrc**

```json
{
  "printWidth": 100,
  "tabWidth": 2,
  "singleQuote": true,
  "trailingComma": "all",
  "bracketSpacing": true,
  "semi": true,
  "useTabs": false,
  "arrowParens": "avoid",
  "endOfLine": "lf"
}
```



### Setting Typescript

**tsconfig.json**

```json
{
  "compilerOptions": {
    "target": "esnext",
    "lib": ["es2017"],
    "allowSyntheticDefaultImports": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "removeComments": false,
    "preserveConstEnums": true,
    "sourceMap": true,
    "allowJs": true,
    "skipLibCheck": true,
    "strict": false,
    "forceConsistentCasingInFileNames": true,
    "esModuleInterop": true,
    "module": "commonjs",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": false,
    "outDir": "dist",
    "baseUrl": "./server"
  },
  "mime": {
    "text/x-typescript": ["ts", "tsx"]
  },
  // "exclude": ["dist"],
  "include": ["**/*.ts"]
}
```

