# tp 3 answers

## question 1
installed versions from `package.json`
- `expo-image-picker` `~58.0.10`
- `expo-location` `~58.0.24`
- `@react-native-async-storage/async-storage` `2.2.0`

## question 2
on the first render `items` starts as `[]` while `AsyncStorage.getItem(STORAGE_KEY)` is still loading without checking `if (loaded)` the second `useEffect` would run right away and write `[]` into async storage wiping out saved items before they finished loading

## question 3
if you close the gallery without picking anything `result.canceled` is `true` our code checks `if (!result.canceled)` before reading `result.assets[0].uri` so it does nothing when canceled

## question 4
modern android uses the system photo picker for `launchImageLibraryAsync` where the user picks one image themselves so the app never reads the rest of the gallery and does not need a runtime permission prompt opening the camera with `launchCameraAsync` accesses the hardware directly so the os asks for camera permission first

## question 5
the button shows
`📍 36.80650, 10.18150`

- latitude `36.80650` first number north south position
- longitude `10.18150` second number east west position

## question 6
- the android share sheet offers Quick Share Messages Gmail Chat Drive Chrome and Copy to clipboard along with a Copy text button at the top
- an item saved without a location shows no map link because `src/app/item/[id].tsx` only renders it when coordinates exist
  ```tsx
  {item.latitude !== undefined && (
    <Pressable onPress={openMap}>
      <Text style={styles.link}>Open the exact spot in Maps</Text>
    </Pressable>
  )}
  ```

## question 7
instead of crashing the app shows an alert saying `Location access was refused.` and stays on the form these lines in `useMyLocation()` inside `src/app/add.tsx` handle it
```ts
const { status } = await Location.requestForegroundPermissionsAsync();
if (status !== 'granted') {
  Alert.alert('Location access was refused.');
  return;
}
```

## final questions

### 1. what is the difference between `npx expo install` and `npm install`
`npm install` grabs the latest version of a package which might not match your expo sdk `npx expo install` checks your expo sdk version and installs the exact version compatible with sdk 58 so native modules work without version issues

### 2. why does the app ask for a permission before using the camera or the location
the camera and gps access private user info like what is around you and where you are android and ios require apps to ask first so users control what each app can access

### 3. name two things this app can do that a website on the same phone could not do as easily
1 open the native android share sheet with `Share.share` and launch external native apps like google maps
2 save data persistently on the device with `AsyncStorage` and copy photos into the app's own file directory with `expo-file-system` so they stay available offline and across reloads
