
## General

Ivy is here! Angular project has been updated from v7 to v14. Going forward only angular versions v14 and above will be supported and with, we have enabled partial ivy compilation.
  - With this change, angular switches from `node-sass` to `sass` (dart)
- IE is no longer supported, hence IE specific keys ('Down', 'Esc', 'Up', etc.) & conditions have been removed.
- Peer dependencies now list `@carbon/styles` instead of `carbon-components` package.
	- All class prefixes within components have been updated from `bx--` to `cds--`, an abbreviation of **C**arbon **D**esign **S**ystem.
- All component and directive prefixes have been changed from `ibm` to `cds`. We still support `ibm` prefix, but we plan on deprecating it before v6. We recommend teams move to `cds` prefix for CCA.

## Changelog
Components not listed have minimal changes and should not effect your migration.

- #### Accordion
	- Added new input properties:
		- `disable` - prevents accordion item from being expanded.
		- `size` - sets the size of the accordion item.
	- Template has been updated to remove list items (`ul`, `li`) to provide better accessibility using `role`.
- #### Button #breaking
	 - Button directive has major changes. The directive no longer supports standalone icons, instead use the newly `cds-icon-button` component.
	- `cdsButton` (Directive)
		- `size` types have been updated to be consistent with other components. We longer supports `normal` value, instead use `md`. A new size option has also been added `2xl`. Hence, following size options can now be used: `sm`, `md` (default), `lg`, `xl`, `2xl`.
		- `type` (Button type), no longer accepts `toolbar-action` as a value.
		- Button directive no longer supports assistive text (tooltips for icon), hence `hasAssistiveText`, `assistiveTextPlacement`, `assistiveTextAlignment` input properties have been removed, if you use these options switch to Icon button.
	- #### Icon button (New)
		- With the changes to tooltip, standalone icon buttons have been separated into a new component. The component covers most of the use cases, but you may need to create a custom icon button. To do so, a `BaseIconButton` component has been created to help you get started.
		- You *will* be able to pass in attributes & `global` classes, see storybook & docs for examples.
- #### Checkbox #breaking 
	- `CheckboxChange` class has been removed.
	- `change` output binding has been removed, instead use the `checked` which supports two-way binding.
	- `size` and `nested` are no longer input properties, remove them.
	- `aria-label` input is now renamed too `ariaLabel` to avoid assigning aria property to component tag.
	- `aria-labelledby` input is now renamed to `ariaLabelledby` to avoid assigning aria property to component tag.
- #### Code snippet
	- Code snippet has been rewritten & now uses `cds-icon-button` component.
	- There are more Input properties to customize code snippet.
		- min/max number of expanded rows, min/max number of collapsed rows, etc. Visit the storybook/documentation to play around with these new properties! 
	- Now uses the `navigator` (browser) API for copying.
- #### Combobox #breaking
	- Now applies disabled styling to label/helper text.
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
- #### Content Switcher #breaking
	- `theme` property wasn't used and has been removed, if you passed this property, remove it.
- #### Context Menu
	- Context menu has been rewritten.
	- Template has been updated to remove list items (`ul`, `li`) to provide better accessibility using `role`.
- #### Datepicker Input #breaking
	- Now applies disabled styling to label/helper text.
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
- #### Date Picker #breaking
	- Custom styling has been removed. If you have used `.dayContainer` css class to target the component,  use the component selector. 
	- `pattern` input has been renamed to `inputPattern` for more clarity.
	- No longer accepts `xl` value for `size`, instead use `lg`.
	-  `theme` has been marked as deprecated, use `cdsLayer` instead.
- #### Dialog #breaking
	- `closeAll` function in `dialog.service.ts` has been removed, use the static `DialogService.closeAll` function instead.
	- Module no longer exports `Tooltip`, `TooltipDefinition`, `TooltipIcon`,`TooltipDirective` or `EllipsesTooltip`. See tooltip changes below.
	- ##### Dialog directive
		- `open` function now accepts an optional component class to open in dialog.
	- ##### Dialog service
		- With changes to Angular, `ComponentFactoryResolver` is no longer injected. We now pass the desired component directly to the placeholder service to render.
	- ##### Overflow menu custom pane
		- Component has been marked as deprecated and will be removed in future versions of Angular. Instead, use the newly created `Toggletip` or `Popover` components
- #### Dropdown #breaking
	- Now applies disabled styling to label/helper text.
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	- `value` input has been removed, use `itemValueKey` instead.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
- ##### File Uploader #breaking
	- `invalidTitle` is a new optional file item attribute, use it to add a summary of the invalid message.
	- The button `size` type is now consistent with button directive, `normal` is no longer an acceptable size option.  Use `sm`, `md`, or `lg`.
	- You can now set the `size` of the file item (`sm`, `md`, `lg` (default)) of the file item.
- #### Grid/Row/Columns #breaking
	- #### Grid
		- Now supports css grid, set `useCssGrid` to `true` to enable. Enabling css grid will automatically update columns to css grid classes.
		- Import the grid variant in your `styles.scss` to get started. We strongly recommend taking a look at the storybook examples to see the new grid options. 
	- #### Row
		- `leftGutter`, `rightGutter`, & `condensed` input have been removed as they are not supported in v11.
	- #### Column
		- New css grid input properties, view Storybook to see the new changes.
- ##### i18n
	- We've removed strings that aren't used in any components.
- ##### Icon
	-  You can now dynamically change the icon via `cdsIcon` input, just make sure it is registered!
- #### Label #breaking
	- Now applies disabled styling to label/helper text.
	- `theme` is now marked as deprecated, instead use `cdsLayer` component. This change applies to both `cdsText` & `cdsTextArea`  directives
	- `labelState` has been input property has now been removed in `cds-label` component, remove it.
	- ##### Input (Directive)
		- All `size` classes are now applied, including `md` (default). No longer accepts `xl` value for `size`, instead use `lg`.
- #### Layer #new
	- A directive that applies layering style to the element it is applied to. This component is an alternative way to apply `light` & `dark` theme to components. You'll notice that going forward, `theme` input has been marked as deprecated for _**most**_ components.
	- Setting level via `ibmLayer` input will automatically update child levels.
	- View storybook & documentation for more information.
- ##### Layout #new
	- Utility directive(s) to help with layout. `cdsStack` directive enables you to use the spacing scale to determine the gap between each stack item.
- #### Modal #breaking
	- FYI - Since we now use partial-ivy compilation, we removed a [`remote scoping`](https://angular.io/errors/NG3003) error from ModalService. A BaseModalService is now introduced, but no change is required on your end.
	- Modal now accepts `md` as a size option and is the default value now.
	- `close` event is now emitted on `Escape` keydown.
	- ##### Modal Header
		- `theme` is now marked as deprecated
	- ##### Modal Service
		- No longer have to inject `ComponentFactoryResolver` if you extend modal service.
- #### Notification #breaking
	- Notification components have been updated to be more accessible out of the box. `inline-notification` (default) & `toast` have the role attribute set to `status` by default, with additional role options of `log` & `alert`.
	- For notifications requiring actions, use the new `ActionableNotification` component, which has the role attribute set to `alertdialog`.
	- `info-square` & `warning-alt` types have been added to all notification variants (inline, toast, actionable).
	- For all notifications, vertical margin have been removed. You can assign the container the new `ibmStack` layout directive to evenly space the notifications.
	- Due to role changes, `toast` & `inline-notification`, no longer support interactive elements (Links, additional buttons, etc.). It is still possible to pass in buttons if you use templates, however, it is highly recommended you should switch to the new `actionable-notification` component.
		- ##### Actionable-notification (New)
			- Supports interactive elements.
			- Set `notificationObj.variant` to `inline` or `toast` to enable respective styling variation.
			- Like toast & inline-notifcation, there are directives to help build custom actionable notifications (`ActionableTitle`, `ActionableSubtitle`, `ActionableButton`, etc.).
		- ##### Notification (Inline)
			- Interactive elements should **NOT** be used with this component.
			- Now has two selectors, `ibm-inline-notification` & `ibm-notification`.
		- ##### Toast
			- Interactive elements should **NOT** be used with this component.
- #### Number #breaking
	-  All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	-  `theme` has been marked as deprecated, use `cdsLayer` instead.
- #### Pagination Nav
	- Now wraps icon in `IconButton` component. Additional props (icon button) have been added to allow customization.
- #### Popover #New
	- Popover directive & popover content component.
	- Content that layers over all other elements on page. The logic for all tooltips is based off the popover component. All tooltips extend popover.
	- For more information view [carbondesignsystem](https://carbondesignsystem.com/components/popover/usage/) or see storybook for usage in Angular. 
- #### Progress Indicator #breaking
	- Tooltips are no longer supported in V11.
		- Use secondary label.
	- Icons have been updated
	- Step interface has had some major changes to better manage progress state
		- `text` has been changed to `label`
		- `optionalText` is now `secondaryLabel`
		- `state` has been removed, instead we have created 2 additional properties `complete` & `invalid` that accept boolean values
		- `Current` state is now managed via `current` (index in array) input property. All steps preceding `current` are set to `complete` (Complete set to true) & following is set to `incomplete` (complete set to false).
		- Additionally, icons are now displayed in the following weighted order `current` ->  `invalid` -> `complete` -> `incomplete`
- ##### Radio #breaking
	- Template has been updated to include `fieldset`, so you no longer have to set `fieldset` explicitly.
		- To go with this change, you can now pass in the `legend` as a string or a template.
	- `invalid` & `warning` states have been added. 
- #### Search #breaking
	- Toolbar search is deprecated & removed in Carbon V11. (Wrapping `ibm-search` in `div.cds--toolbar`)
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
- #### Select #breaking
	- Now applies disabled styling to label/helper text.
		- All `size` classes are now applied, including `md` (default).
			- No longer accepts `xl` value for `size`, instead use `lg`.
	- Custom component `style` have been removed.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
- #### Slider #breaking
	- Now applies disabled styling to label/helper text.
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
- #### Structured List #breaking
	- Improved accessibility, styles are now applied to row on `focus` event.
	- You can now dynamically set `selected` for a List Row
	- `border` input for `cds-structured-list` has been removed
	- You can now align content with margin using `flushed` property
- #### Table #breaking
	- Drag & drop features (neutrino) has been commented out until Carbon supports it out of the box.
	- Filter button has been removed from `TableHeadCell` as it was neutrino based.
	- We've renamed `change` output to `selectedChange` to allow double binding.
	- `size` input from `cdsTableHeadCheckbox` & `cdsTableHead` directive has been removed due to the removal in checkbox component. If you're assigining 
- #### Tabs #breaking
	- Tabs have been rewritten to use buttons instead of `nav` elements, they now use buttons.
	- `type` now accepts `contained` (previously container) & `line` (previously default). This change is made to reflect the naming convention on carbondesignsystem.com.
	- `ibm-tab-header` component has been converted to a directive, hence a button with `ibmTabHeader` should be used.
	- You can now use the new `TabSkeleton` component with `ibm-tab-header-group` to indicate loading (With *ngIf, see storybook).
- #### Theme 
	- Directive that allows you to set the theme `white`, `g10`, `g90`, `g100` to any element.
	- Theme resets the layer count to 1 (Starts from 0).
	- View story & docs for more information.
- #### Tile(s) #breaking
	- We have decided to not add `theme` input prop to ALL of the tiles as it will be removed in next major version, instead use `layer` directive to switch between light & dark theme.
	- `theme` has been marked as deprecated for ALL tiles, use `cdsLayer` instead.
	- You no longer need to remember those long class names! Introduced fold directives for expandable tiles. 
	- Expandable tile now supports `interactive` content. Simply set `interactive` to `true`.
- #### Time picker #breaking
	- Now applies disabled styling to label text.
	- `theme` property will be removed in next major version.
	- Added `size` input property which accepts `sm`, `md`, & `lg`.
		- All `size` classes are applied, including `md` (default).
- #### Toggle #breaking
	- Toggle has been completely rewritten to improve accessibility & flexibility of layout
	- In previous version, `<input type="checkbox">` was used, this has now been switched to `<button role="switch">`
	- `ToggleChange` class is now removed
	- `change` event has been removed, now use `checkedChange` (Same as checkbox) or simply double bind!
- #### Tooltip #breaking
	- Tooltips no longer support interactive content, use `Toggletip` for such situations. The API for tooltip has been updated & the component has been rewritten to use the `Popover` component/directive.
	- Unlike previously, triggers are now predefined for all types of tooltip.
		- `Tooltip` opens on mouseenter (or programmatically)
		- `Tooltip definition` opens on mouse click (or programmatically)
		- `Toggletip` opens on mouse click (or programmatically)
	- API has been simplified to
	- #### Icon Tooltip - `ibm-tooltip-icon` (Removed)
		- Due to accessibility issues, this component has been removed.
		- You can use the new `Icon Button` component as a replacement.
	- #### Tooltip Ellipses - Removed
		- Use tooltip instead (View storybook example)
	- Certain input properties (auto-align) will be available soon.
- #### UI Shell #breaking
	- A lot of the accessibility issues have now been addressed with the shell!
	- #### Header Action (`ibm-header-action`)
		- Now uses icon buttons component, additional property bindings have been added to customize experience.
		- `title` property has been removed in favor of `description`


Let us know if you run into any issues with the update on Slack :) We have a few things in the work to improve documentation & storybook experience.``


<table>
<tr>
<th>Old</th>
<th>New</th>
</tr>

<tr>
<td>

```html
<div ibmTest>TEST</div>
```

</td>

<td>

```html
<div cdsTest>TEST</div>
```

</td>

</tr>

</table>