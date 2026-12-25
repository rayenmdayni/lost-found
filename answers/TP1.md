# tp 1 answers

## question 1
`node_modules/` is ignored by `.gitignore` because it is huge and can be recreated from `package.json` and `package-lock.json` anyone who clones the repo just runs `npm install` in the project folder to get all the packages back

## question 2
two files stay in `src/app` after `npm run reset-project`
- `src/app/_layout.tsx` defines the root stack layout shared by all screens
- `src/app/index.tsx` the main home screen shown when the app opens

## question 3
error message
`Text strings must be rendered within a <Text> component.`

this tells us that in react native raw text cannot sit directly inside a `<View>` every piece of text has to be inside a `<Text>` component replacing `<View>` with `<div>` also fails because react native uses native components and not html tags

## question 4
`keyExtractor` gives `FlatList` a unique string key for each item in the array so react can track which rows were added removed or moved without re-rendering everything if two items have the same `id` react shows a duplicate key warning and list updates can glitch or show the wrong item state

## question 5
before adding an item the counter shows `4 items reported` after adding one item it updates to `5 items reported` both text inputs clear right after pressing add item because of these two lines in `addItem()`
```ts
setTitle('');
setPlace('');
```

## question 6
`items.push(newItem)` changes the existing array in place so the array reference stays the same and react does not know it needs to re-render `setItems([newItem, ...items])` makes a new array with the new item first which tells react that state changed and updates the screen

## question 7
when the state starts with `[]` the counter shows `0 items reported` and the list shows `Nothing reported yet.` from `ListEmptyComponent` an empty state is useful so the user knows the app loaded and is just empty rather than thinking it broke or is still loading

## question 8
in the browser the form and cards stretch across the wide desktop window with web fonts and browser input outlines while on the android emulator everything fits inside a narrow phone screen with native android text and touch feedback

## final questions

### 1. what is the difference between a prop and state
a prop is data passed into a component from its parent like function arguments and the component should not change it state is data managed inside the component with `useState` and changing it with its setter re-renders the component

### 2. why must every piece of text be inside `<Text>`
unlike the web where text can go inside `<div>` or `<p>` react native maps components directly to native android and ios views layout containers like `<View>` cannot render strings on their own only `<Text>` maps to a native text view

### 3. what does `FlatList` do better than writing the cards one by one
`FlatList` renders items from an array automatically adds scrolling supports empty states and separators and only renders what fits near the screen so big lists stay fast and use less memory
