
## General

Ivy is here! Angular project has been updated from v7 to v14. Going forward only angular versions v14 and above will be supported and with, we have enabled partial ivy compilation.
  - With this change, angular switches from `node-sass` to `sass` (dart)
- IE is no longer supported, hence IE specific keys ('Down', 'Esc', 'Up', etc.) & conditions have been removed.
- Peer dependencies now list `@carbon/styles` instead of `carbon-components` package.
	- To get started with dart sass, checkout the `@carbon/styles` [documentations](https://github.com/carbon-design-system/carbon/blob/main/packages/styles/docs/sass.md#using-the-grid).
	- All class prefixes within components have been updated from `bx--` to `cds--`, an abbreviation of **C**arbon **D**esign **S**ystem.
- All component and directive prefixes have been changed from `ibm` to `cds`. We still support `ibm` prefix, but we plan on deprecating it before v6. We recommend teams move to `cds` prefix for CCA.



## Changelog
Components not listed have minimal changes and should not effect your migration.

- #### Accordion
	- Added new input properties:
		- `disable` - prevents accordion item from being expanded.
		- `size` - sets the size of the accordion item.
	- Template has been updated to remove list items (`ul`, `li`) to provide better accessibility using `role`.

- #### Button
	 - Button directive has major changes. The directive no longer supports standalone icons, instead use the newly `cds-icon-button` component.
	- `cdsButton` (Directive)
		- `size` types have been updated to be consistent with other components. We longer supports `normal` value, instead use `md`. A new size option has also been added `2xl`. Hence, following size options can now be used: `sm`, `md` (default), `lg`, `xl`, `2xl`.
		- `type` (Button type), no longer accepts `toolbar-action` as a value as it was not used in v4.
		- Button directive no longer supports assistive text (tooltips for icon), hence `hasAssistiveText`, `assistiveTextPlacement`, `assistiveTextAlignment` input properties have been removed, if you use these options switch to Icon button.
	- #### Icon button (New)

        <table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<button
			[ibmButton]="ibmButton"
			[size]="size"
			[iconOnly]="true"
			[hasAssistiveText]="true"
			[assistiveTextPlacement]="assistiveTextPlacement"
			[assistiveTextAlignment]="assistiveTextAlignment"
			(click)="click($event)">
			<svg class="bx--btn__icon" ibmIcon="copy" size="16"></svg>
			<span class="bx--assistive-text">Icon description</span>
		</button>
        ```

        </td>
        <td>

        ```html
        <cds-icon-button
			buttonId="icon-btn1"
			type="button"
			[kind]="kind"
			[size]="size"
			[align]="align"
			[buttonNgClass]="buttonNgClass"
			[buttonAttributes]="buttonAttributes"
			[disabled]="disabled"
			description="Icon Description"
			(click)="onClick($event)"
			(mouseenter)="onMouseEnter($event)"
			(mouseleave)="onMouseleave($event)"
			(focus)="onFocus($event)"
			(blur)="onBlur($event)">
			<svg class="cds--btn__icon" cdsIcon="copy" size="16"></svg>
        </cds-icon-button>
        ```

        </td>
        </tr>
        </table>
        
		- With the changes to tooltip, standalone icon buttons have been separated into a new component. The component covers most of the use cases, but you may need to create a custom icon button. To do so, a `BaseIconButton` component has been created to help you get started.
		- You *will* be able to pass in attributes & `global` classes, see storybook & docs for examples.

- #### Checkbox
	- `CheckboxChange` class has been removed.
	- `change` output binding has been removed, instead use the `checked` which supports two-way binding.
	- `size` and `nested` are no longer supported input properties, they were not used in v4 - remove them.
	- `aria-label` input is now renamed too `ariaLabel` to avoid assigning aria property to component tag.
	- `aria-labelledby` input is now renamed to `ariaLabelledby` to avoid assigning aria property to component tag.

	    <table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<ibm-checkbox
			checked=""
			(change)=""
			aria-label=""
			aria-labelledby="">
			Checkbox
		</ibm-checkbox>
        ```

        </td>
        <td>

        ```html
		<cds-checkbox
			[(checked)]="checked"
			(checkedChange)="onChange($event)"
			ariaLabel=""
			ariaLabelledby="">
			Checkbox
		</cds-checkbox>
        ```

        </td>
        </tr>
        </table>

- #### Code snippet
	- Code snippet has been rewritten & now uses `cds-icon-button` component.
	- There are more Input properties to customize code snippet.
		- min/max number of expanded rows, min/max number of collapsed rows, etc. Visit the storybook/documentation to play around with these new properties! 
	- Now uses the `navigator` (browser) API for copying.

- #### Combobox
	- Now applies disabled styling to label/helper text.
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<ibm-combo-box theme="light">
			<ibm-dropdown-list></ibm-dropdown-list>
		</ibm-combo-box>
        ```

        </td>
        <td>

        ```html
		<div cdsLayer>
			<cds-combo-box>
				<cds-dropdown-list></cds-dropdown-list>
			</cds-combo-box>
		</div>
        ```

        </td>
        </tr>
        </table>

- #### Content Switcher
	- `theme` property wasn't used and has been removed, if you passed this property, remove it.

- #### Context Menu
	- Context menu has been rewritten.
	- Template has been updated to remove list items (`ul`, `li`) to provide better accessibility using `role`.

- #### Datepicker Input
	- Now applies disabled styling to label/helper text.
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<ibm-date-picker size="xl" theme="light"></ibm-date-picker>
        ```

        </td>
        <td>

        ```html
		<div cdsLayer>
			<cds-date-picker size="lg"></cds-date-picker>
		</div>
        ```

        </td>
        </tr>
        </table>

- #### Date Picker
	- Custom styling has been removed. If you have used `.dayContainer` css class to target the component,  use the component selector. 
	- `pattern` input has been renamed to `inputPattern` for more clarity.
	- No longer accepts `xl` value for `size`, instead use `lg`.
	-  `theme` has been marked as deprecated, use `cdsLayer` instead.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<ibm-date-picker
			pattern="pattern"
			size="xl"
			theme="light">
		</ibm-date-picker>
        ```

        </td>
        <td>

        ```html
		<div cdsLayer>
			<ibm-date-picker
				inputPattern="pattern"
				size="lg">
			</ibm-date-picker>
		</div>
        ```

        </td>
        </tr>
        </table>

- #### Dialog
	- `closeAll` function in `dialog.service.ts` has been removed, use the static `DialogService.closeAll` function instead.
	<table>
	<tr>
	<th>Old:</th>
	<th>New:</th>
	</tr>
	<tr>
	<td>

	```ts
	const dialogService = inject(DialogService);
	func() {
		// Deprecated
		dialogService.closeAll();
	}
	```

	</td>
	<td>

	```ts
	func() {
		DialogService.closeAll();
	}
	```

	</td>
	</tr>
	</table>

	- Module no longer exports `Tooltip`, `TooltipDefinition`, `TooltipIcon`,`TooltipDirective` or `EllipsesTooltip`. See tooltip changes below.

	- ##### Dialog directive
		- `open` function now accepts an optional component class to open in dialog.
	- ##### Dialog service
		- With changes to Angular 14, `ComponentFactoryResolver` is no longer injected. We now pass the desired component directly to the placeholder service to render.
	- ##### Overflow menu custom pane
		- Component has been marked as deprecated and will be removed in future versions of Angular. Instead, use the newly created `Toggletip` or `Popover` components which provide more functionality.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
			<button
				[ibmOverflowMenu]="templateRef"
				[customPane]="true"
				placement="bottom"
				[offset]="{ x: -8, y: 0 }">
				<svg ibmIcon="settings" size="16"></svg>
			</button>
			<ng-template #templateRef>
				<div style="padding: 0 1rem;">
					TEMPLATE
				</div>
			</ng-template>
        ```

        </td>
        <td>

        ```html
		<span cdsToggletipLabel>Label</span>
		<cds-toggletip>
			<button cdsToggletipButton>
				<svg ibmIcon="settings" size="16"></svg>
			</button>
			<div cdsToggletipContent>
				<div style="padding: 0 1rem;">
					TEMPLATE
				</div>
			</div>
		</cds-toggletip>
        ```

        </td>
        </tr>
        </table>

- #### Dropdown
	- Now applies disabled styling to label/helper text.
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	- `value` input has been removed, use `itemValueKey` instead.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<ibm-dropdown theme="light" size="xl">
			<ibm-dropdown-list></ibm-dropdown-list>
		</ibm-dropdown>
        ```

        </td>
        <td>

        ```html
		<div cdsLayer>
			<cds-dropdown size="lg">
				<cds-dropdown-list></cds-dropdown-list>
			</cds-dropdown>
		</div>
        ```

        </td>
        </tr>
        </table>

- ##### File Uploader
	- `invalidTitle` is a new optional file item attribute, use it to add a summary of the invalid message.
	- The button `size` type is now consistent with button directive, `normal` is no longer an acceptable size option.  Use `sm`, `md`, or `lg`.
	- You can now set the `size` of the file item (`sm`, `md`, `lg` (default)) of the file item.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<ibm-file-uploader size="normal">
		</ibm-file-uploader>
        ```

        </td>
        <td>

        ```html
			<cds-file-uploader size="lg">
			</cds-file-uploader>
        ```

        </td>
        </tr>
        </table>

- #### Grid/Row/Columns
	- #### Grid
		- Now supports css grid, set `useCssGrid` to `true` to enable. Enabling css grid will automatically update columns to css grid classes. CSS Grid is the default grid enabled by carbon styles.
		- Import the grid variant in your `styles.scss` to get started. We strongly recommend taking a look at the storybook examples to see the new grid options.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```scss
		// Previously you had to import styles
		@import '~carbon-components/css/carbon-components';
        ```

        </td>
        <td>

        ```scss
		// Specify the grid type you want to use, v4 uses `flex-grid`
		// No need to set feature flag to true if you want to use css grid
		@use '@carbon/styles' with (
			$use-flexbox-grid: true	
		);
		// or directly import if you want to use both types of grids
		@use '@carbon/styles/scss/grid/flexbox';
        ```

        </td>
        </tr>
        </table>

	- #### Row
		- `leftGutter`, `rightGutter`, & `condensed` input have been removed as they are not supported in v11. If you are using these props, remove them.
	- #### Column
		- New css grid input properties, view Storybook to see the new changes.
- ##### i18n
	- We've removed strings that aren't used in any components.

- ##### Icon
	-  You can now dynamically change the icon via `cdsIcon` input, just make sure it is registered!

- #### Label
	- Now applies disabled styling to label/helper text.
	- `theme` is now marked as deprecated, instead use `cdsLayer` component. This change applies to both `cdsText` & `cdsTextArea`  directives
	- `labelState` has been input property has now been removed in `cds-label` component, remove it.
	- ##### Input (Directive)
		- All `size` classes are now applied, including `md` (default). No longer accepts `xl` value for `size`, instead use `lg`.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<ibm-label>
			Label
			<input ibmText theme="light" size="xl"/>
		</ibm-label>
        ```

        </td>
        <td>

        ```html
		<!-- You can continue to use `cds-label` wrapper but going forward
		we recommend you switch to `cds-text-label` or`cds-text-area`
		wrapper to have more control of upcoming features -->
		<div cdsLayer>
			<cds-label>
				Label
				<input cdsText size="lg"/>
			</cds-label>
		</div>
        ```

        </td>
        </tr>
        </table>

- #### Layer
	- A directive that applies layering style to the element it is applied to. This component is an alternative way to apply `light` & `dark` theme to components. You'll notice that going forward, `theme` input has been marked as deprecated for _**most**_ components.
	- Setting level via `ibmLayer` input will automatically update child levels.
	- View storybook for more information.

- ##### Layout
	- Utility directive(s) to help with layout. `cdsStack` directive enables you to use the spacing scale to determine the gap between each stack item.

- #### Modal
	- FYI - Since we now use partial-ivy compilation, we removed a [`remote scoping`](https://angular.io/errors/NG3003) error from ModalService. A BaseModalService is now introduced, but no change is required on your end.
	- Modal now accepts `md` as a size option and is the default value now.
	- `close` event is now emitted on `Escape` keydown.
	- ##### Modal Header
		- `theme` is now marked as deprecated
	- ##### Modal Service
		- No longer have to inject `ComponentFactoryResolver` if you extend modal service due to Angular 14 changes.

- #### Notification #breaking
	- Notification components have been updated to be more accessible out of the box. `inline-notification` (default) & `toast` have the role attribute set to `status` by default, with additional role options of `log` & `alert`.
	- For notifications requiring actions, use the new `ActionableNotification` component, which has the role attribute set to `alertdialog`.
	- `info-square` & `warning-alt` types have been added to all notification variants (inline, toast, actionable).
	- For all notifications, vertical margin have been removed. You can assign the container the new `ibmStack` layout directive to evenly space the notifications.
	- Due to role changes, `toast` & `inline-notification`, no longer support interactive elements (Links, additional buttons, etc.). It is still possible to pass in buttons if you use templates, however, it is highly recommended you should switch to the new `actionable-notification` component.
		- ##### Actionable-notification (New)
			- Supports interactive elements.
			- Set `notificationObj.variant` to `inline` or `toast` to enable respective styling variation.
			- Like toast & inline-notifcation, there are directives to help build custom actionable notifications (`ActionableTitle`, `ActionableSubtitle`, `ActionableButton`).
		- ##### Notification (Inline)
			- Interactive elements should **NOT** be used with this component.
			- Now has two selectors, `ibm-inline-notification` & `ibm-notification`.
		- ##### Toast
			- Interactive elements should **NOT** be used with this component.

- #### Number
	-  All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	-  `theme` has been marked as deprecated, use `cdsLayer` instead.
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<ibm-number	theme="light" size="xl">
		...
	</ibm-number>
    ```

    </td>
    <td>

    ```html
	<div cdsLayer>
		<cds-number size="lg"></cds-number>
	</div>
    ```

    </td>
    </tr>
    </table>

- #### Pagination Nav
	- Now wraps icon in `IconButton` component. Additional props (icon button) have been added to allow customization.

- #### Popover
	- Popover directive & popover content component.
	- Content that layers over all other elements on page. The logic for all tooltips is based off the popover component. All tooltips extend popover.
	- For more information view [carbondesignsystem](https://carbondesignsystem.com/components/popover/usage/) or see storybook for usage in Angular. 

- #### Progress Indicator
	- Tooltips are no longer supported in V11, `tooltip` has been removed from `Step` interface.
		- Use secondary label.
	- Icons have been updated
	- Step interface has had some major changes to better manage progress state
		- `text` has been changed to `label`
		- `optionalText` is now `secondaryLabel`
		- `state` has been removed, instead we have created 2 additional properties `complete` & `invalid` that accept boolean values
		- `Current` state is now managed via `current` (index in array) input property. All steps preceding `current` are set to `complete` (Complete set to true) & following is set to `incomplete` (complete set to false).
		- Additionally, icons are now displayed in the following weighted order `current` ->  `invalid` -> `complete` -> `incomplete`
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<ibm-progress-indicator
		[steps]="steps">
	</ibm-progress-indicator>
	<ibm-placeholder></ibm-placeholder>
    ```

	```ts
	steps = [
		{
			text: 'First',
			optionalText: 'Optional text',
			state: ['invalid', 'incomplete']
		}
	]
	```

    </td>
    <td>

    ```html
	<cds-progress-indicator
		[steps]="steps">
	</cds-progress-indicator>
    ```

	```ts
	steps = [
		{
			label: 'First',
			secondaryLabel: 'Optional text',
			complete: false,
			invalid: true
		}
	]
	```

    </td>
    </tr>
    </table>

- ##### Radio
	- Template has been updated to include `fieldset`, so you no longer have to set `fieldset` explicitly.
		- To go with this change, you can now pass in the `legend` as a string or a template.
	- `invalid` & `warning` states have been added.
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<fieldset class="bx--fieldset">
		<legend class="bx--label">LABEL</legend>
		<ibm-radio-group>
			<ibm-radio>Zero</ibm-radio>
			<ibm-radio>One</ibm-radio>
			<ibm-radio>Two</ibm-radio>
			<ibm-radio>Three</ibm-radio>
		</ibm-radio-group>
	</fieldset>
    ```

    </td>
    <td>

    ```html
	<!-- 
	Wraps all radios in a fieldset now, 
	can pass string or template in label
	-->
	<ibm-radio-group label="label">
		<ibm-radio>Zero</ibm-radio>
		<ibm-radio>One</ibm-radio>
		<ibm-radio>Two</ibm-radio>
		<ibm-radio>Three</ibm-radio>
	</ibm-radio-group>
    ```

    </td>
    </tr>
    </table>


- #### Search
	- Toolbar search is deprecated & removed in Carbon V11. (Wrapping `ibm-search` in `div.cds--toolbar`)
	- All `size` classes are now applied, including `md` (default).
		- No longer accepts `xl` value for `size`, instead use `lg`.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<ibm-search theme="light" size="xl"></ibm-search>
    ```

    </td>
    <td>

    ```html
	<div cdsLayer>
		<cds-search size="lg"></cds-search>
	</div>
    ```

    </td>
    </tr>
    </table>

- #### Select
	- Now applies disabled styling to label/helper text.
		- All `size` classes are now applied, including `md` (default).
			- No longer accepts `xl` value for `size`, instead use `lg`.
	- Custom component `style` have been removed.
	- `theme` has been marked as deprecated, use `cdsLayer` instead.
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<ibm-select theme="light" size="xl">
		...
	</ibm-select>
    ```

    </td>
    <td>

    ```html
	<div cdsLayer>
		<cds-select size="lg">
			...
		</cds-select>
	</div>
    ```

    </td>
    </tr>
    </table>

- #### Slider
	- Now applies disabled styling to label/helper text.

- #### Structured List
	- Improved accessibility, styles are now applied to row on `focus` event.
	- You can now dynamically set `selected` for a List Row
	- `border` input did not apply any styles hence, has been removed. If you are using this prop, remove it.
	- You can now align content with margin using `flushed` property

- #### Table #breaking
	- Drag & drop features (neutrino) has been commented out until Carbon supports it out of the box.
	- Filter button has been removed from `TableHeadCell` as it was neutrino based.
	- We've renamed `change` output to `selectedChange` to allow double binding.
	- `size` input from `cdsTableHeadCheckbox` & `cdsTableHead` directive has been removed due to the removal in checkbox component. If you're these properties remove them.
 
- #### Tabs
	- Tabs have been rewritten to use buttons instead of `nav` elements.
	- `type` now accepts `contained` (previously container) & `line` (previously default). This change is made to reflect the naming convention on carbondesignsystem.com.
	- `ibm-tab-header` component has been converted to a directive, hence a button with `ibmTabHeader` should be used.
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<ibm-tab-header-group type="container">
		<ibm-tab-header [paneReference]="content1">
			Content 1
		</ibm-tab-header>
	</ibm-tab-header-group>

	<ibm-tab #content1>
		Tab Content 1
	</ibm-tab>
    ```

    </td>
    <td>

    ```html
	<cds-tab-header-group type="contained">
		<button cdsTabHeader [paneReference]="content1">
			Content 1
		</button>
	</cds-tab-header-group>

	<cds-tab #content1>
		Tab Content 1
	</cds-tab>
    ```

    </td>
    </tr>
    </table>

	- You can now use the new `TabSkeleton` component with `ibm-tab-header-group` to indicate loading (With *ngIf, see storybook).

- #### Theme 
	- Directive that allows you to set the theme `white`, `g10`, `g90`, `g100` to any element.
	- Theme resets the layer count to 1 (Starts from 0).
	- View story & docs for more information.

- #### Tile(s)
	- We have decided to not add `theme` input prop to ALL of the tiles as it will be removed in next major version, instead use `layer` directive to switch between light & dark theme.
	- `theme` has been marked as deprecated for ALL tiles, use `cdsLayer` instead.
	- You no longer need to remember those long class names! Introduced fold directives for expandable tiles. 
	- Expandable tile now supports `interactive` content. Simply set `interactive` to `true`.

- #### Time picker & Time picker select
	- Now applies disabled styling to label text.
	- `theme` property will be removed in next major version.
	- Added `size` input property which accepts `sm`, `md`, & `lg`.
		- All `size` classes are applied, including `md` (default).
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<ibm-timepicker	theme="light" size="xl">
		...
	</ibm-timepicker>
    ```

    </td>
    <td>

    ```html
	<div cdsLayer>
		<cds-timepicker size="lg">
			...
		</cds-timepicker>
	</div>
    ```

    </td>
    </tr>
    </table>

- #### Toggle
	- Toggle has been completely rewritten to improve accessibility & flexibility of layout
	- In previous version, `<input type="checkbox">` was used, this has now been switched to `<button role="switch">`
	- `ToggleChange` class is now removed
	- `change` event has been removed, now use `checkedChange` (Same as checkbox) or simply double bind!
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<ibm-toggle (toggleChange)="func($event)" (change)="func($event)">
	</ibm-toggle>
    ```

    </td>
    <td>

    ```html
	<cds-toggle [(checked)]="checked" (checkedChange)="func($event)">
	</cds-toggle>
    ```

    </td>
    </tr>
    </table>


- #### Tooltip
	- Tooltips no longer support interactive content, use `Toggletip` for such situations. The API for tooltip has been updated & the component has been rewritten to use the `Popover` component/directive.
	- Unlike previously, triggers are now predefined for all types of tooltip according to Carbon standards.
		- `Tooltip` opens on mouseenter (or programmatically)
		- `Tooltip definition` opens on mouse click (or programmatically)
		- `Toggletip` opens on mouse click (or programmatically)
	- API has been simplified and no longer need to add `ibm-placeholder` as all tooltip components are designed to be inline.
	<table>
    <tr>
    <th>Old:</th>
    <th>New:</th>
    </tr>
    <tr>
    <td>

    ```html
	<!-- Template for dynamic content-->
	<ng-template #template let-tooltip="tooltip">
		<p>This is some tooltip text.</p>
		<div class="bx--tooltip__footer">
			<a href="/" class="bx--link">Learn More</a>
		</div>
	</ng-template>

	<div class="bx--tooltip__label">
		{{triggerText}}
		<span
			[ibmTooltip]="template"
			[offset]="offset"
			trigger="click"
			[placement]="placement">
			<div role="button">
				<svg ibmIcon="information--filled" size="16"></svg>
			</div>
		</span>
	</div>
	<ibm-placeholder></ibm-placeholder>
    ```

    </td>
    <td>

    ```html
	<span cdsToggletipLabel>Toggletip label</span>
	<cds-toggletip
	[isOpen]="isOpen"
	[align]="align"
	(isOpenChange)="isOpenChange($event)">
		<button cdsToggletipButton>
			<svg ibmIcon="information--filled" size="16"></svg>
		</button>
		<!-- Dynamic content wrapper-->
		<div cdsToggletipContent>
			<p>This is some tooltip text.</p>
			<div class="bx--tooltip__footer">
				<a href="/" class="bx--link">Learn More</a>
			</div>
		</div>
	</cds-toggletip>
    ```

    </td>
    </tr>
    </table>


	- #### Icon Tooltip - `ibm-tooltip-icon` (Removed)
		- Due to accessibility issues, this component has been removed.
		- You can use the new `Tooltip` or `Icon button` component as a replacement.
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
			<ibm-tooltip-icon content="Setting">
				<svg>...</svg>
			</ibm-tooltip-icon>
        ```

        </td>
        <td>

        ```html
		<cds-tooltip description="Setting">
			<svg>...</svg>
		</cds-tooltip>
        ```

        </td>
        </tr>
        </table>

	- #### Tooltip Ellipses - `ibmEllipsisTooltip` - Removed
		- Use tooltip instead
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
			<span
			class="ellipsis"
			ibmEllipsisTooltip>
				Tooltip for ellipsis because 
				I can and I am really really
				long
			</span>
			<ibm-placeholder></ibm-placeholder>
        ```

        </td>
        <td>

        ```html
		<cds-tooltip
		description="Tooltip for ellipsis because I can and I am really really long">
			<!-- Set style to make the text overflow -->
			<span class="overflowText">
				Tooltip for ellipsis because I can 
				and I am really really long
			</span>
		</cds-tooltip>
        ```

        </td>
        </tr>
        </table>

	- Certain input properties (auto-align) will be available soon.
- #### UI Shell
	- A lot of the accessibility issues have now been addressed with the shell!
	- #### Header Action (`ibm-header-action`)
		- Now uses icon buttons component, additional property bindings have been added to customize experience.
		- `title` property has been removed in favor of `description`
		<table>
        <tr>
        <th>Old:</th>
        <th>New:</th>
        </tr>
        <tr>
        <td>

        ```html
		<ibm-header>
			...
			<ibm-header-global>
				<ibm-header-action title="action">
					<svg ibmIcon="fade" size="20"></svg>
				</ibm-header-action>
			</ibm-header-global>
		</ibm-header>
        ```

        </td>
        <td>

        ```html
		<cds-header>
			...
			<cds-header-global>
				<cds-header-action description="action">
					<svg cdsIcon="fade" size="20"></svg>
				</cds-header-action>
			</cds-header-global>
		</cds-header>
        ```

        </td>
        </tr>
        </table>


Let us know if you run into any issues with the migration on Slack. We have a few things in the work to improve documentation & storybook experience.
