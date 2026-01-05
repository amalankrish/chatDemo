# CLAUDE.md - AI Assistant Guide for chatDemo

## Project Overview

**chatDemo** is an iOS tutorial application demonstrating a real-time chat room using Parse.com as the Backend-as-a-Service (BaaS). It was created as a companion to the blog tutorial "iOS Tutorial: Creating a chat room using Parse.com".

- **Platform:** iOS 5.0+
- **Language:** Objective-C
- **IDE:** Xcode 4.3.1+
- **Architecture:** Tab-based UITabBarController with embedded view controllers
- **Backend:** Parse.framework v0.4.40
- **License:** MIT

## Directory Structure

```
chatDemo/
├── README.md                    # Project documentation
├── CLAUDE.md                    # This file - AI assistant guide
├── chatDemo.xcodeproj/          # Xcode project configuration
│   └── project.pbxproj          # Build settings and file references
├── chatDemo/                    # Main source directory
│   ├── main.m                   # App entry point
│   ├── DMAppDelegate.h/m        # App delegate with Parse initialization
│   ├── DMChatRoomViewController.h/m  # Main chat functionality
│   ├── DMFirstViewController.h/m     # Placeholder tab 1
│   ├── DMSecondViewController.h/m    # Placeholder tab 2
│   ├── chatCell.h/m             # Custom UITableViewCell for messages
│   ├── Reachability.h/m         # Apple's network detection utility
│   ├── chatDemo-Info.plist      # App configuration
│   ├── chatDemo-Prefix.pch      # Precompiled header
│   └── en.lproj/
│       ├── MainStoryboard.storyboard  # UI layout
│       └── InfoPlist.strings
└── Parse.framework/             # Third-party backend framework
```

## Key Source Files

### Core Application

| File | Purpose |
|------|---------|
| `DMAppDelegate.m` | Initializes Parse SDK, sets up default user preferences |
| `DMChatRoomViewController.m` | Main chat UI, message handling, Parse queries, keyboard management |
| `chatCell.m` | Custom table cell for displaying chat messages |
| `Reachability.m` | Network connectivity detection (Apple sample code) |

### DMChatRoomViewController.m (Primary File)

This is the main file containing chat functionality (~428 lines):

- **Message submission** via `textFieldShouldReturn:`
- **Message loading** via `loadLocalChat` with Parse queries
- **Dynamic cell sizing** via `tableView:heightForRowAtIndexPath:`
- **Keyboard handling** via notification observers
- **Pull-to-refresh** using Parse's EGO refresh component

**Key Constants:**
```objc
#define TABBAR_HEIGHT 49.0f
#define TEXTFIELD_HEIGHT 70.0f
#define MAX_ENTRIES_LOADED 25
```

## Architecture Patterns

### MVC Pattern
- **Model:** NSMutableArray (`chatData`) holding NSDictionary objects
- **View:** UITableView with custom `chatCell`, Storyboard layouts
- **Controller:** View controllers managing UI and data flow

### Message Data Structure
```objc
@{
    @"text": @"Message content",
    @"userName": @"Sender name",
    @"date": [NSDate date]
}
```

### Parse Integration
- **Class name:** `"chatroom"`
- **Cache policy:** `kPFCachePolicyCacheThenNetwork`
- **Query pattern:** Ordered by `createdAt` ascending

## Build Configuration

### Memory Management
- **ARC enabled** for all files except `Reachability.m`
- `Reachability.m` uses `-fno-objc-arc` compiler flag (manual memory management)

### Required Frameworks
```
UIKit, Foundation, CoreGraphics, SystemConfiguration,
CFNetwork, Security, AudioToolbox, MobileCoreServices, QuartzCore
```

### Bundle Settings
- **Identifier:** `com.cognoscens.chatDemo`
- **Orientations:** Portrait, Landscape Left, Landscape Right
- **Device:** armv7 architecture

## Coding Conventions

### Naming
| Type | Convention | Example |
|------|------------|---------|
| Classes | `DM` prefix + PascalCase | `DMChatRoomViewController` |
| Properties | camelCase | `chatData`, `tfEntry` |
| Methods | camelCase, verb-first | `loadLocalChat`, `registerForKeyboardNotifications` |
| Constants | UPPER_SNAKE_CASE | `MAX_ENTRIES_LOADED` |

### Code Style
- Use `@synthesize` for property synthesis (Xcode 4 style)
- IBOutlets for Interface Builder connections
- Block-based callbacks for async Parse operations
- NSNotificationCenter for keyboard and reachability events

## Development Workflow

### Building
1. Open `chatDemo.xcodeproj` in Xcode
2. Select iOS Simulator or connected device
3. Build and Run (Cmd+R)

### Parse Configuration
Parse credentials are in `DMAppDelegate.m`:
```objc
[Parse setApplicationId:@"QIH9NZnfICel96LMKLVwkkoHxYyHjv3ZJBxCe9kS"
              clientKey:@"AEGfslh18prPvZysXmjn61hagygBSfcYTJdSISw7"];
```
*Note: These are demo credentials. Replace with your own for production.*

### Adding New Features
1. New view controllers should follow the `DM` prefix convention
2. Add to the tab bar controller in `MainStoryboard.storyboard`
3. Register for necessary notifications in `viewWillAppear:`
4. Unregister in `viewWillDisappear:` or `dealloc`

## Important Considerations for AI Assistants

### When Modifying Code

1. **Memory Management:** Check if file uses ARC before adding/modifying code
   - Most files: ARC enabled, no manual retain/release
   - `Reachability.m`: Manual memory management required

2. **Parse API:** This uses Parse SDK v0.4.40 (legacy)
   - Use `PFObject` for data storage
   - Use `PFQuery` for data retrieval
   - Always handle async callbacks properly

3. **UI Updates:** Must be on main thread
   ```objc
   dispatch_async(dispatch_get_main_queue(), ^{
       [self.tableView reloadData];
   });
   ```

4. **Keyboard Handling:** Already implemented in `DMChatRoomViewController`
   - Uses `UIKeyboardDidShowNotification` and `UIKeyboardWillHideNotification`
   - Adjusts view frame based on keyboard height

### Common Tasks

**Adding a new message field:**
```objc
NSDictionary *message = @{
    @"text": textContent,
    @"userName": [[NSUserDefaults standardUserDefaults] objectForKey:@"Chat Name"],
    @"date": [NSDate date]
};
```

**Querying Parse:**
```objc
PFQuery *query = [PFQuery queryWithClassName:@"chatroom"];
[query orderByAscending:@"createdAt"];
query.cachePolicy = kPFCachePolicyCacheThenNetwork;
[query findObjectsInBackgroundWithBlock:^(NSArray *objects, NSError *error) {
    // Handle results
}];
```

### Files to Avoid Modifying

- `Reachability.h/m` - Apple sample code, complex manual memory management
- `Parse.framework/*` - Third-party binary framework
- `*.xcuserdata/*` - User-specific Xcode settings

### Deprecated APIs in Use

This codebase uses some deprecated iOS APIs that were current for iOS 5:
- `sizeWithFont:constrainedToSize:lineBreakMode:` - Use `boundingRectWithSize:options:attributes:context:` for iOS 7+
- Direct frame manipulation - Consider Auto Layout for modern iOS

## Testing

No automated tests are included. Manual testing:
1. Launch app in simulator
2. Enter chat name when prompted
3. Type message and press Return to send
4. Pull down to refresh messages
5. Verify network connectivity alerts work (toggle airplane mode)

## Git Workflow

- Main development happens on feature branches
- Commit messages should be descriptive
- Current branch: `claude/add-claude-documentation-oq2a9`

## External Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| Parse.framework | 0.4.40 | Backend services, data storage, real-time sync |

*Note: Parse.com service was shut down in 2017. This code requires a Parse Server backend or the original Parse.com service.*

## Resources

- [Parse iOS Guide](https://docs.parseplatform.org/ios/guide/) (Parse Platform docs)
- [Original README](README.md)
- [Icon Sweet](http://iconsweets2.com/) - Icons used
- [Subtle Patterns](http://subtlepatterns.com/) - Background patterns
