# tp 2 answers

## question 1
exact typescript message on `STARTER_ITEMS` in `src/app/index.tsx`
```
Property 'claimed' is missing in type '{ id: string; title: string; place: string; }' but required in type 'Item'.
```
typescript complains because `Item` in `src/types.ts` now requires a `claimed: boolean` field while the old `STARTER_ITEMS` array in `index.tsx` and `newItem` in `addItem` only had `id` `title` and `place`

## question 2
- the counter line shows `3 items reported · 2 still waiting for their owner` because 2 of the 3 starter items have `claimed: false`
- the footer shows `Running on android` on the emulator or `Running on web` in the browser
- that word comes from `Platform.OS` imported from `react-native` which detects the current operating system at runtime

## question 3
both `Index` and `AddScreen` are wrapped inside `<ItemsProvider>` in `_layout.tsx` when `AddScreen` calls `addItem(...)` from `useItems()` it updates the shared `items` state in `ItemsProvider` react then re-renders the screens using that context so when `router.back()` returns to `Index` the new item is already there and the counter goes up

## question 4
the detail screen reads the `id` from the route with the expo router hook
```ts
const { id } = useLocalSearchParams<{ id: string }>();
```
then it finds the matching item using `items.find((candidate) => candidate.id === id)`

## question 5
after turning on the switch on an unclaimed item and going back to the list
- on the card opacity drops to `0.6` from `cardClaimed` and a green `✓ Claimed` badge shows up
- in the counter line the waiting count goes down by 1
- on an iphone `<Switch>` renders the native ios toggle switch instead of android's material switch

## question 6
in the browser going to `/item/999` shows `This item does not exist (anymore).` with a `Back to the list` link because `items.find(...)` returns `undefined` for `999`

the `Alert.alert` confirmation dialog does not appear in the browser because native alert dialogs only work on a device or emulator so pressing remove this item on web does nothing

## exercise 8 navigation map

```text
+------------------------------------------+
|            _layout.tsx                   |
|   wraps all screens in <ItemsProvider>   |
|   holds items state + actions            |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
|  index.tsx  route: /                     |
|  context used: items                     |
|  shows list counter and report button    |
+------------------------------------------+
     |                             |
     | tap + Report an item        | tap an item card
     | <Link href="/add">          | <Link href="/item/[id]">
     v                             v
+---------------------------+  +----------------------------------+
|  add.tsx  route: /add     |  |  item/[id].tsx                   |
|  presented as modal       |  |  route: /item/42                 |
|  context used: addItem()  |  |  context used:                   |
|  form to add new item     |  |    items toggleClaimed()         |
|                           |  |    removeItem()                  |
+---------------------------+  +----------------------------------+
     |                             |
     | save -> router.back()       | remove -> confirm -> router.back()
     | or close modal              | back arrow or back link if missing
     +-------------> index.tsx <---+
```

## final questions

### 1. why did the list have to move from `index.tsx` into a context
because state inside `index.tsx` is local to that screen moving `items` and its update functions into `ItemsContext` above `<Stack>` in `_layout.tsx` lets `index.tsx` `add.tsx` and `item/[id].tsx` share the same data

### 2. what do the square brackets in `item/[id].tsx` mean
square brackets create a dynamic route in expo router `[id]` acts as a placeholder that matches any value in that url part like `/item/1` or `/item/999` and passes it to the screen through `useLocalSearchParams()`

### 3. what does `router.back()` do to the stack
`router.back()` pops the current screen off the top of the navigation stack showing the previous screen underneath
