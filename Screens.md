# Home Screen Documentation

## Code Analysis

The **Home Screen** is responsible for determining the user's authentication state and facilitating navigation to other parts of the driver app. It checks the local storage for a user profile (`StoredKey.PROFILE`) and displays a menu card if the profile is found, or redirects the user to the login screen otherwise.

### Key Features

1. **State Management**:
   - The `profile` state is initialized as an empty object (`{}`).
   - The `setProfile` function updates the state when a profile is retrieved.

2. **Local Storage**:
   - Uses `StorageService.get(StoredKey.PROFILE)` to check if the user is logged in and has a stored profile.
   - Redirects the user to the login screen if no profile is found.

3. **UI Rendering**:
   - Displays a clickable `Card` component that navigates to the **Menu Screen** if the user is authenticated.
   - If no profile is found, it renders an empty fragment (`<></>`), effectively showing nothing.

4. **Navigation**:
   - Automatically navigates to the **Login Screen** if no profile is found.
   - Clicking the card navigates to the **Menu Screen**.

### Potential Issues and Observations

1. **Asynchronous Profile Loading**:
   - The `StorageService.get` method is asynchronous and is called directly in the component body, which might trigger unnecessary re-renders.
   
2. **Empty State Handling**:
   - When the profile is not yet loaded, the UI shows an empty fragment. A loading indicator could improve the user experience.

3. **Error Handling**:
   - The code assumes that the `StorageService.get` method always succeeds. However, failure scenarios (e.g., storage issues or corrupted data) are not explicitly handled.

---

## Flow of Operations

The Home Screen’s operations are divided into three main stages: **initial state setup**, **profile retrieval**, and **conditional rendering**. Below is a detailed breakdown:

### 1. Initial State Setup

- **State Initialization**:
  - The `profile` state is initialized to an empty object (`{}`).
  - A new instance of `StorageService` is created to manage local data.

- **Storage Service Setup**:
  - The `StorageService.get` method is used to check if a profile exists in the local storage.

---

### 2. Profile Retrieval

- **Action**:
  - The screen calls `StorageService.get(StoredKey.PROFILE)` to fetch the user’s profile.

- **Outcome**:
  - **If the profile exists**:
    - The profile is stored in the `profile` state using `setProfile(data)`.
  - **If the profile does not exist**:
    - The user is redirected to the **Login Screen** using `navigation.navigate('Login')`.

---

### 3. Conditional Rendering

- **Authenticated State**:
  - If the `profile` is successfully loaded:
    - A `Card` component is displayed, allowing the user to navigate to the **Menu Screen**.
    - **UI Elements**:
      - `Card.Cover`: Displays a header image.
      - `Card.Title`: Displays the text "Menu".
    - **Navigation**:
      - Clicking the card triggers `navigation.navigate("Menu")`.

- **Unauthenticated State**:
  - If no profile is available, the component returns an empty fragment (`<></>`), resulting in a blank screen.

---

## Code Walkthrough

### Key Functions

1. **Profile Retrieval**:
   - The `StorageService.get` method is used to fetch the user profile from local storage:
     ```typescript
     storageService.get(StoredKey.PROFILE).then((data: any) => {
         if (!data) {
             navigation.navigate('Login');
         }
         setProfile(data);
     });
     ```

2. **UI Rendering**:
   - The card is rendered conditionally based on the presence of a profile:
     ```typescript
     if (profile) {
         return (
             <Card style={{ margin: '2%', maxHeight: 140 }} onPress={() => navigation.navigate("Menu")}>
                 <Card.Cover source={require('@assets/menu-header.jpg')} style={{ maxHeight: 100 }} />
                 <Card.Title title="Menu" titleStyle={{ alignSelf: 'flex-end', fontWeight: 'bold' }} />
             </Card>
         );
     }
     ```

3. **Navigation**:
   - If no profile is found, the user is redirected to the Login Screen:
     ```typescript
     if (!data) {
         navigation.navigate('Login');
     }
     ```

---

## Observations

1. **Improved Loading State**:
   - The screen should ideally display a loading indicator while retrieving the profile asynchronously.

2. **Error Handling**:
   - Introduce error handling for the `StorageService.get` method to manage scenarios where the storage retrieval fails.

3. **Navigation Dependencies**:
   - Ensure that the navigation stack includes the `Login`, `Menu`, and `Home` screens for a seamless flow.

---

### Let me know if additional details are required or if further documentation is needed for other components!
