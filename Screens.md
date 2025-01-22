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

# Login Screen Documentation

## Code Analysis

The **Login Screen** serves as the entry point for users to authenticate into the app using their private key (`nsecInput`). It leverages the Nostr protocol for authentication and interacts with local storage and backend services.

### Key Features

1. **Authentication Workflow**:
   - The user enters their private key (`nsecInput`).
   - The app decodes the private key and derives the public key using `nip19.decode` and `getPublicKey`.
   - The public key is used to query the backend for the user’s profile using `NodeService.queryEvent`.
   - On successful authentication:
     - Saves the `nsec` and the user profile in local storage.
     - Redirects the user to the `Nostrlivery` screen.
   - On failure:
     - Removes the stored `nsec`.
     - Displays a toast message to indicate login failure.

2. **Pre-authentication Checks**:
   - Verifies the presence of the `NODE_NPUB` (node's public key) in storage. If missing, navigates to the `NodeSelectionScreen`.
   - Checks if the `PROFILE` is already present in storage. If so, skips the login process and navigates directly to the `Nostrlivery` screen.

3. **UI Elements**:
   - **TextInput**: For the private key (`nsecInput`), with secure entry enabled.
   - **ActionButton**: A custom button to trigger the authentication process.

4. **Error Handling**:
   - Displays an error toast if authentication fails or the profile is not found.

---

## Flow of Operations

The Login Screen’s operations are divided into three key stages: **pre-authentication checks**, **authentication process**, and **UI rendering**. Below is a detailed breakdown:

### 1. Pre-authentication Checks

- **Node Public Key Validation**:
  - Uses `StorageService.areValuesPresent(StoredKey.NODE_NPUB)` to check if the `NODE_NPUB` exists in local storage.
  - **Outcome**:
    - If the key is missing, the user is redirected to the **Node Selection Screen**.

- **Profile Validation**:
  - Uses `StorageService.areValuesPresent(StoredKey.PROFILE)` to check if the user is already logged in.
  - **Outcome**:
    - If the profile exists, the user is redirected directly to the `Nostrlivery` screen.

---

### 2. Authentication Process

- **User Input**:
  - The user enters their private key (`nsecInput`) into a secure text input field.

- **Decode Private Key**:
  - Decodes the `nsecInput` to retrieve the public key using `nip19.decode` and `getPublicKey`.

- **Query for Profile**:
  - Uses the `NodeService.queryEvent` method to query the backend for the user’s profile based on the derived public key.

- **Profile Found**:
  - **Actions**:
    - Stores the `nsec` in local storage: `StorageService.set(StoredKey.NSEC, nsecInput)`.
    - Stores the user profile in local storage: `StorageService.set(StoredKey.PROFILE, profile)`.
    - Redirects the user to the `Nostrlivery` screen using `navigation.navigate("Nostrlivery")`.

- **Profile Not Found**:
  - **Actions**:
    - Removes the stored `nsec`: `StorageService.remove(StoredKey.NSEC)`.
    - Displays a toast notification to indicate login failure.

---

### 3. UI Rendering

- **Header**:
  - Displays the text "Login" at the top of the screen with a bold font style.

- **Form**:
  - A text label prompting the user to "Enter your nsec."
  - A secure `TextInput` field for the private key.
  - An `ActionButton` labeled "Enter" with a purple background, triggering the authentication process when pressed.

---

## Code Walkthrough

### Key Functions

1. **authenticate**:
   - Handles the main authentication workflow:
     ```typescript
     const authenticate = async () => {
         await storageService.set(StoredKey.NSEC, nsecInput);

         const profile = await nodeService.queryEvent({
             kinds: [0],
             authors: [getPublicKey(nip19.decode(nsecInput).data as Uint8Array)],
         });

         if (!isEmpty(profile)) {
             await storageService.set(StoredKey

# Menu Screen Documentation

## Code Analysis

The **Menu Screen** allows the user (likely a company or driver) to manage their menu items. This screen provides functionality for adding, editing, removing, and displaying menu items while integrating with the Nostr protocol for decentralized data management.

### Key Features

1. **Menu Management**:
   - Users can:
     - View their menu items grouped by categories.
     - Add new menu items.
     - Edit existing menu items.
     - Remove menu items.

2. **Data Persistence**:
   - The menu data is fetched from the backend using the `NodeService` and stored locally in `StorageService` under the `StoredKey.MENU` key.
   - Updates to the menu are synced with the backend using signed events via the `NostrService`.

3. **Grouped Menu Display**:
   - The `menu` items are grouped by their categories using the `groupBy` utility function and displayed in sections with subheaders.

4. **Integration with Nostr Protocol**:
   - Menu updates and events are signed using `NostrService.signNostrEvent` and `NostrService.signNostrliveryEvent` before being sent to the backend with `NodeService.postEvent`.

5. **UI Elements**:
   - **Menu List**: Items are displayed with a title, description, price, and image.
   - **Action Buttons**:
     - **Add Item**: Navigates to the "Menu Item" screen for adding new items.
     - **Edit**: Navigates to the "Menu Item" screen with the selected item's data.
     - **Delete**: Removes the selected item with a confirmation alert.

6. **Dynamic Updates**:
   - The menu list updates dynamically when the user navigates back to the screen or performs any action (e.g., adding, editing, or deleting items).

---

## Flow of Operations

The Menu Screen’s operations can be divided into **initial setup**, **data fetching and synchronization**, and **user interactions**. Below is a detailed breakdown:

### 1. Initial Setup

- **State Management**:
  - `menu`: Stores the list of menu items (initially an empty array).
  - `forceUpdate`: A reducer function to trigger UI updates after state changes.

- **Service Initialization**:
  - Instances of `StorageService`, `NostrService`, and `NodeService` are created to handle data storage, event signing, and backend communication, respectively.

---

### 2. Data Fetching and Synchronization

- **Menu Fetching from Backend**:
  - The `useEffect` hook is used to fetch the menu data from the backend when the screen mounts.
  - **Workflow**:
    1. Retrieve the private key (`nsec`) from `StorageService`.
    2. Decode the private key to fetch the public key (`getPublicKey`).
    3. Use `NodeService.queryEvent` to query menu events from the backend.
    4. Assign an `index` to each menu item (TODO: Improve this logic).
    5. Update the `menu` state and store the menu in `StorageService`.

- **Navigation-Based Synchronization**:
  - When the user navigates back to the Menu Screen (`isNavigation` is true), the menu is reloaded from local storage (`StoredKey.MENU`).

---

### 3. User Interactions

- **Add Menu Item**:
  - Clicking the "Add Item" button navigates to the **Menu Item Screen** for adding a new item:
    ```javascript
    <ActionButton title={"Add Item"} color={"purple"} onPress={() => navigation.navigate("Menu Item")} />
    ```

- **Edit Menu Item**:
  - Clicking the pencil icon for a menu item navigates to the **Menu Item Screen** with the selected item's data:
    ```javascript
    const edit = async (index: number) => {
        navigation.navigate("Menu Item", { index });
    };
    ```

- **Remove Menu Item**:
  - Clicking the delete icon for a menu item triggers a confirmation alert. If confirmed:
    1. The item is removed from the `menu` array.
    2. The updated menu is signed and sent to the backend using `NostrService` and `NodeService`.
    3. The updated menu is stored locally, and the UI is refreshed:
    ```javascript
    const remove = async (index: number) => {
        if (index > -1) {
            menu.splice(index, 1);
        }
        const nsec = await storageService.get(StoredKey.NSEC);
        const menuUpdateEvent = nostrService.signNostrEvent(nsec, 30000, [["n", "menu"]], menu);
        const event = nostrService.signNostrliveryEvent(nsec, "PUBLISH_EVENT", { event: menuUpdateEvent });
        await nodeService.postEvent(event);
        await storageService.set(StoredKey.MENU, menu);
        setMenu(menu);
        forceUpdate();
    };
    ```

---

### 4. Menu Rendering

- **Grouped Display**:
  - Menu items are grouped by category using the `groupBy` utility function:
    ```javascript
    const categories = groupBy(menu, "Categories");
    ```
  - Each category is rendered as a section with subheaders and a list of items.

- **Menu Item Display**:
  - Each menu item includes:
    - An image (`Image`).
    - Title, price, and description (`List.Item`).
    - Action buttons for editing and deleting.

- **Example Rendering**:
  ```javascript
  {Object.keys(categories).map((category: string) =>
      <>
          <List.Subheader>{category}</List.Subheader>
          {categories[category].map((i: any) =>
              <List.Item
                  key={i.index}
                  title={i["Name"] + " - " + i["Price"]}
                  description={i["Description"]}
                  left={() => <Image style={{ width: 60, height: 60 }} source={{ uri: i["Image URL"] }} />}
                  right={() =>
                      <>
                          <TouchableOpacity style={{ marginRight: '2%' }} onPress={() => edit(i.index)}>
                              <List.Icon icon="pencil" />
                          </TouchableOpacity>
                          <TouchableOpacity onPress={() => removeAlert(i["Name"], i.index)}>
                              <List.Icon icon="delete" />
                          </TouchableOpacity>
                      </>
                  }
              />
          )}
      </>
  )}
