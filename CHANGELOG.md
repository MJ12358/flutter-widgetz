# Flutter Widgetz

## [17.0.3]

- Update dependencies.

## [17.0.2]

- Update dependencies.

## [17.0.0]

- Update Flutter and standalone UI packages.
- Fix lints.

## [16.0.1]

- Fix reorderable list/sliver second-to-last item issue.

## [16.0.0]

- Update minimum Dart version to 3.12.
- Update minimum Flutter version to 3.44.
- Fix lints.
- Fix deprecated parameters.
- Fix reorderable list/sliver to account for visual vs logical indices.
- Remove `CustomReorderableListView` `default` and `builder` constructors, as these were fixed in a Flutter update.
- Remove `CustomReorderableSliverList` `builder` and `list` constructors.

## [15.3.0]

- Add `onTap` to `CustomTextField`.
- Add more comments.
- Fix more lints.
- Update dependencies.

## [15.2.5]

- Fix some lints.
- Add more comments.
- Update dev dependencies.

## [15.2.4]

- Fix static analysis warning: "part-of directive uses a library name"

## [15.2.3]

- Remove reliance on nested `ListView` inside `SettingsSection`.

## [15.2.2]

- Fix `SettingsTile` time dilation tile.

## [15.2.1]

- Add optional `ScrollController` param to `GroupedListView`.
- Fix `CustomSlider` label.

## [15.2.0]

- Introduce `SegmentedSwitch` widget.
- Update dependencies.

## [15.1.3]

- Add mounted safeguards inside `onChange` within Fields.

## [15.1.2]

- Update semantics in `CheckboxField`.

## [15.1.1]

- Optimize `CustomTextField` to only update when necessary and avoid unnecessary writes to the controller.
- Update example.

## [15.1.0]

- Add `semanticsLabel` to `CheckboxField`.
- Add `semanticsLabel` to `CustomTextField` `suffixIcon` when using help.
- Fix issues with focus within `CustomSearchBar`.
- Simplify scroll controller ownership within `FadedScroll`.

## [15.0.3]

- Fix issues with `PopScope` within `CustomScaffold`.

## [15.0.1]

- **BREAKING**:
  - Rename `CustomDialogOption` widget.
  - Rename `CustomReorderableSliverList` widget.
  - Rename `FadedScroll` widget.
- Refactor `FadedScroll`.
- Update comments.
- Update example.

## [14.3.4]

- Add `controller` param to `FadedScrollable`.

## [14.3.3]

- Fix `FadedScrollable` when used inside dialogs.

## [14.3.2]

- Debounce scroll notifications within `FadedScrollable`.
- Propagate the scroll notification within `FadedScrollable`.

## [14.3.1]

- Add `fadedScrollable` param to `CustomDialog`.
- Update example.

## [14.3.0]

- Add `FadedScrollable` widget.
- Add `CustomProgressIndicator`.`positioned` factory.
- Update example app.
- Update Flutter.

## [14.2.1]

- Fix `PopScope` callback issue in `CustomScaffold`.
- Update example app to account for this scenario.

## [14.2.0]

- Implement `bottomSheet` inside `CustomScaffold` that does not cover body.
- Remove deprecated `WillPopScope` for `PopScope`.
- Update example app.

## [14.1.3]

- Add `isDisabled` param to `SaveButton`.

## [14.1.2]

- Modify `CheckboxField` styling.

## [14.1.1]

- Use `primary`.`blackOrWhite` in `CustomCard` title.

## [14.1.0]

- Add `CustomCard` widget.

## [14.0.2]

- **BREAKING**:
  - Add `DropdownField` `bottomSheet` and `dialog` constructors.
    - Remove `icon` param in favor of `suffixIcon`.
    - Remove `isDense` param.
    - Remove `isExpanded` param.
- Add `SafeArea` around modals.
- Add separators to `DropdownField` `items`.
- Add `isEmpty` to some `InputDecorator`s.
- Fix `DropdownField` input height.
- Update comments.
- Update example.

## [13.2.1]

- Add `onTap` to `CustomInputDecorator`.

## [13.2.0]

- Add `separatorBuilder` to `CustomDialog.List`.
- Add default constructor for `CustomReorderableListView`.

## [13.1.3]

- Add `controller` to `SettingsList`.

## [13.1.2]

- Fix `colorPicker` bottom sheet overlapping software keys on Android >= 15.

## [13.1.1]

- Revert change to exclude `ExcludeFocus` on suffix icons.
- This is to allow better keyboard navigation.

## [13.1.0]

- Add optional `onAccept` and `onCancel` to `CustomDialog.alert`.

## [13.0.3]

- Fix `CustomAutocomplete` initial value.

## [13.0.2]

- Fix `CustomAutocomplete` suffix icon.
- Utilize `SizedBox.shrink` to better communicate intent.
- Update example app.

## [13.0.1]

- Stop using `ExcludeFocus` on suffix icons.

## [13.0.0]

- **BREAKING**:
  - Remove `initialValue` from `CustomTextField` in favor of `value`.
  - This is to allow for a built-in `TextEditingController`.

## [12.1.1]

- Improve semantics.

## [12.1.0]

- Modify `groupHeaderBuilder` within `GroupedListView` and `GroupedSliverList` to accomidate access to the items within said group.
- Update example app.

## [12.0.3]

- Optimize `GroupedListView` and `GroupedSliverList`.
- Update example app.

## [12.0.2]

- Wrap some widgets in `Semantics` to expose identifier.

## [12.0.1]

- Remove `Flexible` from `Settings` tile to avoid render issues.

## [12.0.0]

- Upgrade Flutter SDK.
- Rename `RadioGroup` to `RadioFieldGroup`.
- Update example app.

## [11.4.3]

- Add `cacheHeight` and `cacheWidth` to `CustomImage`.
- Add `use24HourFormat` to `TimeField`.
- Fix `CustomDialog.simple` child sizing.
- Fix `DateTimeField` `showTimePicker` not using `use24HourFormat` parameter properly.
- Update example app.

## [11.4.2]

- Fix `CustomText` help dialog styling.
- Fix `CustomSlider` platform styles.
- Fix `Settings.timeDilation` issues.

## [11.4.1]

- Fix `CustomInputDecorator` and `CustomText` focus when closing `help` dialog.

## [11.4.0]

- Add `alignment` to `Alert`.
- Add `duration` to `Alert`.
- Fix `CustomText` help dialog title when null.
- Fix `CustomTextField` help dialog title when null.
- Fix `CustomInputDecorator` `border`.
- Add `help` to `CustomInputDecorator`.

## [11.3.1]

- Allow nullable `subtitle` param in `CustomAppBar.subtitled`.

## [11.3.0]

- Add `AnimatedSize` to `Alert`.
- Change `closeIcon` from `GestureDetector` to `InkWell` on `Alert` child.

## [11.2.0]

- Add `iconChecked` factory constructor to `CustomPopupMenuItem`.

## [11.1.3]

- Add `color` param to `CustomPlaceholder.flashlight`.
- Add `addAutomaticKeepAlives` to `CustomSliverList`.
- Update example assets and pages.

## [11.1.2]

- Add `Alert.info` factory constructor.
- Fix overflowing `Alert` child.

## [11.1.1]

- Fix `DateTimeField` comment template.
- Add `use24hourFormat` param to `DateTimeField`.
- Add `onTap` param to `SettingsTile.switched`.
- Update example app.

## [11.1.0]

- Add `FlavorBanner` widget.

## [11.0.0]

- Update Flutter to latest version.
- Fix popup menu padding issues.
- Utilize new `ColorScheme` getters.
- Replace `Color`.`value` with `toARGB32`.
- Replace `withOpacity` with `withValues`.
- Replace `MaterialStateProperty` with `WidgetStateProperty`.

## [10.4.2]

- Add `CustomDialog.simple`.
- Optimize `SettingsTile` default values.
- Utilize `CustomDialog.simple` within `CustomTextField.help`.

## [10.4.1]

- Add `restorationId` to `CustomAutocomplete`.
- Add `onChanged` to `SettingsTile.timeDilation`.

## [10.4.0]

- Add `CustomDialog.alert` constructor.
- Add `SettingsTile.orientation` constructor.

## [10.3.1]

- Add `labelText` to `CustomText` widget.

## [10.3.0]

- Introduce `CustomText` widget.

## [10.2.1]

- Add `skipDateEntry` to `DateTimeField`.

## [10.2.0]

- Introduce `KeyboardVisibility` widget.
- Add `restorationId` to `CustomScaffold`.

## [10.1.0]

- Add `restorationId` to `CustomTextField`.

## [10.0.0]

- Introduce `DateTimeField`.
- Add `memory` factory to `AvatarGroup`.
- Add `entryMode` and `pickerMode` to `DateField`.
- Add `entryMode` to `DateRangeField`.
- Add `entryMode` to `TimeField`.
- Add `debounce` to `CustomSearchBar`.

- **BREAKING**:
  - `ColorPicker`
    - Remove the default title.
  - `ColorField`
    - Remove the default label text.
  - `CustomListTile`
    - Utilize super key for Dismissible key.

## [9.7.1]

- Use `CustomDialog` when displaying help on `CustomTextField`.
- Add `actions` param to `CustomDialog`.
- Fix `contentPadding` on `CustomDialog`.

## [9.7.0]

- Introduce `DownloadButton` widget.

## [9.6.0]

- Introduce `ExpandableFab` widget.

## [9.5.1]

- Add `style` param to `CustomTextField`.

## [9.5.0]

- Add `dynamicFab` option to `CustomScaffold` to hide/show FloatingActionButton on scroll.

## [9.4.3]

- Add `builder` constructor to `CustomReorderableListView` to fix indexing issue in the original Flutter widget.

## [9.4.2]

- Add `focusNode` param to `SearchBar`.

## [9.4.0]

- Add `GroupedSliver`.
- Add `Marquee`.

## [9.3.1]

- Use type param in `CustomDialog`.

## [9.3.0]

- Add `checkbox` and `radio` factories to `CustomDialog`.
- Add `clipBehavior`, `physics` and `shrinkWrap` to `GroupedListView`.

## [9.2.0]

- Add `CustomDialog`.
- Add `CustomSliverReorderableList`.
- Add `PageStorageKey` to `CustomDrawer`.
- Add color param to `CustomPlaceholder`.
- Add padding param to `CustomTabBar`.

## [9.1.0]

- Add `RestartWidget`.

## [9.0.1]

- Fix imageProvider not updating in `CustomImage`.

## [9.0.0]

- Refactor some default values.
- Adjust default first/last dates in `DateField` and `DateRangeField`.
- Add `didUpdateWidget` where applicable for consistency.
- Add optional `timer` to `Countdown` and `Poll`.
- Change `duration` field to `value` in `DurationPicker`.
- Add `static` factory to `RatingBar`.
- Adjust button height to conform with touch target sizing.
- Require `onChanged` where applicable for consistency.

## [8.0.5]

- Fix programmatic updating of `DurationPicker`.

## [8.0.4]

- Fix programmatic updating of `DropdownField`.

## [8.0.3]

- Fix `DropdownField` menu overflow.
- Add `isDone` to `Countdown`.

## [8.0.2]

- Add more super params to `CustomReorderableListView`.

## [8.0.1]

- Reuse `trailingText` on `CustomListTile`.

## [8.0.0]

- Add `childPadding` to `Accordion`.
- Add `spacing` to `SettingsTile.colorPicker`.

- **BREAKING**:
  - `Accordian`
    - Use Widget instead of String for `title`.
    - Remove unnecessary style due to the above.
  - `Alert`
    - Use Widgets instead of IconData.
  - `AppBar`
    - Opt for Widget only `title` and `subtitle`.
  - `AuthButton`
    - Use Widget instead of String for `text`, now called `child`.
    - Remove unnecessary style due to the above.
  - `AutoComplete`
    - Use widget instead of IconData.
  - `AvatarGroup`/`Avatar`
    - Use Widget instead of IconData.
  - `CheckboxGroup`
    - Use Widget instead of IconData.
  - `ColorPicker`/`ColorField`
    - Use Widget instead of IconData.
    - Use Widget for `title` instead of String.
  - `Countdown`
    - Remove text and use widgets for labels.
  - `CounterField`
    - Use Widgets instead of IconData,
  - `DateField`/`DateRangeField`
    - User Widgets instead of IconData.
  - `DropdownField`
    - Use Widgets instead of IconData.
  - `DuelingPicklist`
    - Use Widgets instead of Strings for labels.
  - `DurationField`
    - Use Widget instead of IconData.
  - `CustomElevatedButton`
    - Use Widget instead of String for `text`, now called `child`.
  - `CustomFloatingActionButton`
    - Use Widget instead of IconData for `icon`, now called `child`.
  - `CustomInputDecorator`
    - Remove text in favor of child.
    - Use Widget instead of IconData.
  - `Link`
    - Use Widget instead of String.
    - Remove unnecessary style due to the above.
  - `CustomListTile`
    - Remove text and use widgets for title/subtitle etc.
  - `CustomPopupMenuItem`
    - Use Widget instead of String for `text`, now called `child`.
  - `RadioGroup`
    - Use Widget instead of IconData.
  - `SaveButton`
    - Use Widget instead of String for `text`, now called `child`.
  - `CustomSearchBar`
    - Use Widget instead of IconData.
  - `CustomSimpleDialogOption`
    - Use Widget instead of String for `text`, now called `child`.
  - `CustomSlider`
    - Use Widgets instead of IconData.
  - `SpacedColumn`
    - Opt for spacer widget instead of spacing.
  - `SpacedRow`
    - Opt for spacer widget instead of spacing.
    - Use Widget instead of String for `title`.
    - Remove unnecessary style due to the above.
  - `CustomTextField`
    - Opt for help widget instead of helpText.
    - Use Widget instead of IconData.
  - `TimeField`
    - Use Widget instead of IconData.
  - `Welcome`
    - Use Widgets instead of Strings.

## [7.8.1]

- Fix default title on `ColorPicker.compact`.

## [7.8.0]

- Add `compact` named constructor to `ColorPicker`.

## [7.7.2]

- Add params to `CustomScaffold`.

## [7.7.1]

- Fix `CustomBottomAppBar` coloring.

## [7.7.0]

- Add `CustomListView`.

## [7.6.0]

- Add `GroupedListView`.
- Fix `RatingBar` background color.

## [7.5.1]

- Fix a comment template.
- Allow `semanticLabel` on `CustomDrawer`.

## [7.5.0]

- Add `licenses` named constructor to `SettingsTile`.

## [7.4.2]

- Add missing onChanged handler to a settingsTile.

## [7.4.1]

- Make `WelcomeBackground` a public widget.

## [7.4.0]

- Add `immersiveMode` and `timeDilation` named constructors to `SettingsTile`.

## [7.3.1]

- Fix color of `WelcomeContent` asset.

## [7.3.0]

- Add `darkMode` named constructor to `SettingsTile`.

## [7.2.1]

- Fix `WelcomeContent` asset color.

## [7.2.0]

- Introduce `Welcome` widget.

## [7.1.1]

- Fix default behavior of physics in `SettingsList`.

## [7.1.0]

- Add `colorPicker` named constructor to `SettingsTile`.

## [7.0.1]

- Fix screenshot links.

## [7.0.0]

- **BREAKING**:
  - `CustomDrawer`
    - Require `delegate` but add `count` and `builder` named constructors.
  - `Countdown`
    - Rename a named constructor for consistancy.
  - `FeedbackBar`
    - Use widgets instead of strings for items.

- Other:
  - Introduce `Settings` set of widgets.
  - Add `color` param to `CustomDrawer`.
  - Add `package` param to `CustomImage`.
  - Upload some screenshots.

## [6.5.2]

- Fix `InputDecorator` assert to allow empty string.

## [6.5.1]

- Modify `CustomImage.dynamic` string parsing.

## [6.5.0]

- Add `DirectionalPad` widget.
- Add `orientation` param to `FeedbackBar`.
- Add `backgroundColor` to `Shimmer`.

## [6.4.0]

- Add `FeedbackBar` widget.

## [6.3.0]

- Add `RatingSummary` widget.

## [6.2.1]

- Fix `errorWidget` not showing in `CustomImage`.

## [6.2.0]

- Add `dynamic` constructor to `CustomImage`.

## [6.1.0]

- Add `CustomInputDecorator` widget.
- Add `PercentIndicator` widget.
- Add `Poll` widget.
- Add `crossAxisAlignment`, `height` and `notchMargin` params to `CustomBottomAppBar`.
- Add `backgroundColor` to `CustomProgressIndicator`.
- Allow 0 - 100 values for `CustomProgressIndicator` and `PercentIndicator`.
- Fix possible issue with TextInputAction.newline in `CustomTextField`.
- Fix `Countdown` date overflow.

## [6.0.0]

- **BREAKING**:
  - `ColorField`
    - Require `modalBuilder` but add `bottomSheet` and `dialog` named constructors.
    - Change behavior of `defaultStringForColor`.
  - `ColorPicker`
    - Require `decoration` but add `circle` and `rectangle` named constructors.
  - `Countdown`
    - Require `decoration` but add `circle` and `rectangle` named constructors.
  - `Link`
    - Remove `text` named constructor in favor of an implicit one.

- Other:
  - Add min/max width params to `AuthButton`.
  - Use `CustomImage` within `CustomAvatar`.
  - Fix `Countdown` default text/separator colors.
  - Add `enableFeedback` param to `CustomBottomNavigationBar`.
  - Add `autofocus` and `clipBehavior` to `CustomFloatingActionButton`.
  - Add `flashlight` constructor to `CustomPlaceholder`.
  - Add more params to `CustomProgressIndicator`.
  - Edit/add comments.

## [5.4.0]

- Add `CustomBottomAppBar` widget.
- Add `alignment`, `opacity` and `scale` params to `CustomImage`.

## [5.3.2]

- Add `primaryColor` and `trailingText` params to `CustomListTile`.

## [5.3.1]

- Allow nullable image params.

## [5.3.0]

- Add `CustomImage` widget.
- Add `memory` constructor to `CustomAvatar`.

## [5.2.1]

- Add `dense` param to `CustomListTile`.

## [5.2.0]

- Add `CustomAppBar` widget.
- Add `CustomListTile` widget.
- Add `CustomTabBar` widget.
- Update example app.

## [5.1.2]

- Fix `Autocomplete` height when compared to other fields.

## [5.1.1]

- Fix `Button` minWidth and textColor.
- Fix `SaveButton` transition height.

## [5.1.0]

- Add `AuthButton` widget.
- Add `Shimmer` widget.

## [5.0.3]

- Use `ThemeData.estimateBrightnessForColor` method instead when getting `ColorExtension.brightness`.

## [5.0.2]

- Add index params to `CustomBottomNavigationBar` and `CustomNavigationRail`.

## [5.0.1]

- **BREAKING**:
  - Increase Dart sdk minimum version.

## [4.9.4]

- Update `CustomTextField.onEditingComplete` to default next/previous/unfocus nodes.
- Prevent `CustomOrientationBuilder.onChanged` from running on initialization.

## [4.9.3]

- Add `onChanged` param to `CustomOrientationBuilder`.

## [4.9.2]

- Make `CustomNavigationRail` scrollable.
- Update lints.

## [4.9.1]

- Add `onEditingComplete` param to `CustomTextField`.
- Put Spaced Column/Row defaultFilter into own function.

## [4.9.0]

- Add filtered constructor to `SpacedColumn` and `SpacedRow`.

## [4.8.0]

- Add spacer param to `SpacedColumn` and `SpacedRow`.

## [4.7.0]

- Add `CustomProgressIndicator`.

## [4.6.0]

- Add `CustomLayoutBuilder`.
- Add `CustomNavigationRail`.

## [4.5.0]

- Add `Countdown` widget.
- Optimize ThemeData calls.

## [4.4.0]

- Add FocusNodes to Inputs.

## [4.3.0]

- Add `DurationField`.
- Add `DurationPicker`.

## [4.2.0]

- Add icon param to `DropdownField`.
- Fix DropdownField density.
- Add `mainAxisExtent` param to `CustomSliverGrid.count`.
- Add `CustomSliverGrid.extent` factory.
- Add general constructors for `CustomSliverGrid` and `CustomSliverList`.
- Add `mainAxisSize` param to `SpacedRow`.

## [4.1.0]

- Add `CustomOrientationBuilder`.

## [4.0.0]

- **BREAKING**:
  - Change 'Input' naming to 'Field' to avoid conflicts and to better conform to standards.

## [3.3.0]

- Add `ColorField`.
- Allow null for `ColorPicker.shape` and `ColorPicker.title`;

## [3.2.0]

- Add `AvatarGroup`.
- Add `CustomBadge`.
- Add `CustomButton`.
- Add `DateRangeField`.
- Add `DuelingPicklist`.
- Add `TimeField`.
- Add `shape` param to `ColorPicker`.
- Fix errorBuilder in Avatar factories.

## [3.1.0]

- Update dependency constraints.

## [3.0.0]

- **BREAKING**:
  - Update to Material 3.

## [2.0.0]

- **BREAKING**:
  - Refactor widgets to conform to standards.

## [1.3.12]

- Add `Carousel`.

## [1.3.11]

- Add `ReorderableListView.separated`.
- Add `Link`.

## [1.3.10]

- Increase tap target of `CheckboxField`.
- Add more params to `ColorPicker` and adjust contrast.

## [1.3.9]

- Add more params to `CustomSearchBar`.
- Use Flutter duration constant.

## [1.3.8]

- Increase tap target of `DropdownField`.
- Add a param to `CustomScaffold`.

## [1.3.7]

- Add more params to `SpacedColumn`.

## [1.3.6]

- Add `checked` and `icon` factories to `CustomPopupMenuItem`.
- Add `checked`, `icon` and `tile` factories to `CustomSimpleDialogOption`.

## [1.3.5]

- Refactor `CustomSimpleDialogOption` and `CustomPopupMenuItem`.

## [1.3.4]

- Add `CustomPopupMenuItem`.
- Add `icon` param to `CustomAvatar`.
- Add `padding` param to `CustomPlaceholder`.

## [1.3.3]

- Add `count` factory to `CustomSliverGrid`.

## [1.3.2]

- Add hintText to `CustomTextField`.
- Add scrollPadding to `CustomAutocomplete`.
- Add titleStyle to `Accordion`.
- Add titleStyle to `SpacedRow`.
- Add more docs.

## [1.3.1]

- Add `padding` to `CustomSliverList` and `CustomSliverGrid`.
- Add more docs and comments.

## [1.3.0]

- Add `CustomSliverList` widget.

## [1.2.2]

- Revise theming.

## [1.2.1]

- Fix elevated button text color.

## [1.2.0]

- Add save button.

## [1.1.0]

- Add drawer and floating action button.

## [1.0.1]

- Hotfix scaffold context.

## [1.0.0]

- Initial release!

## [0.0.6]

- Add rating bar.

## [0.0.5]

- Add more comments.
- Add padding options to search bar.
- Add more params to scaffold.

## [0.0.4]

- Add more comments.
- Allow more user defined params.

## [0.0.3]

- Hotfix checkbox onChanged.

## [0.0.2]

- Add `CustomScaffold` widget.
- Allow more user params with `CustomSearchBar`.
- Set default icon on `DateField`.

## [0.0.1]

- Initial developer preview.
