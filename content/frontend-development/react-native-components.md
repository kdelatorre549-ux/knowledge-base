---
title: React Native Components
date: 2026-12-12
tags:
  - frontend
  - react-native
---

In React Native, every screen is built from **components**, which are reusable pieces of the interface. Instead of HTML tags like `<div>` and `<p>`, React Native has its own core components that turn into real iPhone and Android views ([React Native docs](https://reactnative.dev/docs/components-and-apis)).

## The Core Components I Use Most

| Component | What it does | Like in HTML |
|---|---|---|
| `View` | A box that holds other components | `<div>` |
| `Text` | Shows text (all text must be inside one) | `<p>`, `<span>` |
| `Image` | Shows a picture | `<img>` |
| `TextInput` | A box where users type | `<input>` |
| `Pressable` | Makes anything tappable | `<button>` |
| `ScrollView` | A section that scrolls | a scrolling `<div>` |
| `FlatList` | A long, efficient list | a list built with a loop |

## Making My Own Component

When I use the same piece of UI more than once, I turn it into a component. Here's a card I use in BusyBee to show a lead:

```javascript
function LeadCard({ name, company, nextStep }) {
  return (
    <View style={styles.card}>
      <Text style={styles.name}>{name}</Text>
      <Text>{company}</Text>
      <Text style={styles.next}>Next: {nextStep}</Text>
    </View>
  );
}
```

Now I can write `<LeadCard name="Ana" company="Acme" nextStep="Call Friday" />` anywhere.

## Props vs. State

- **Props** are information passed *into* a component, like `name` above. The component can't change them.
- **State** is information a component keeps and *can* change, like how many glasses of water someone logged today.

```javascript
const [glasses, setGlasses] = useState(0);
// Tapping the button adds one
<Pressable onPress={() => setGlasses(glasses + 1)}>
  <Text>Add a glass</Text>
</Pressable>
```

When state changes, React Native redraws the screen automatically.

## Lists: FlatList vs. ScrollView

I use `ScrollView` for short screens and `FlatList` for long lists, like a list of leads. `FlatList` only draws the rows on screen, so it stays fast with hundreds of items.

## Related Pages

- Moving between screens: [[frontend-development/navigation-with-expo-router|Navigation with Expo Router]]
- Making components look good: [[frontend-development/styling-and-layout|Styling and Layout]]
- Making components accessible: [[design-and-ux/accessibility-checklist|Accessibility Checklist]]
- Setting up the project first: [[tools-and-setup/expo-and-react-native|Expo and React Native]]
