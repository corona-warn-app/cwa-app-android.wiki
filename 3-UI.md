# Table of Content

* [UI Architecture](#ui-architecture)
* [Conventions](#conventions)
  * [View IDs](#view-ids)
  * [Layout Files](#layout-files)
    * [XML Layout](#xml-layout)
    * [Kotlin Class](#kotlin-class)
  * [Strings](#strings)
    * [Non Translatable Strings](#non-translatable-strings)
  * [Dimensions](#dimensions)
  * [Colors](#colors)
  * [Styles](#styles)
  * [Drawables](#drawables)
  * [Formatter](#formatter)

# UI Architecture

We went with the [Navigation Component](https://developer.android.com/guide/navigation) to navigate between fragments. This means that each screen is represented by a Fragment and with the Navigation we navigate from one destination to another. These Fragments are embedded either in the `MainActivity` or in the `OnboardingActivity`, whereas the `LauncherActivity` just decides which Activity has to be launched based on the onboarding status. If the onboarding has been finished successfully the user will be from now on only get to the `MainActivity`. Due to some bugs, we had during navigation the `BaseFragment` was introduced to handle these issues, therefore only `doNavigate(action)` should be used in this application.

We have also opted for the general use of [Data Bindings](https://developer.android.com/topic/libraries/data-binding), so you shouldn't access views with `findViewbyId(id)` or via the Kotlin synthetic properties. To transform all the stuff you need in the UI we decided to fully go with formatters. Mainly they are used to format the values we have in our ViewModels. Here we decided to not create one ViewModel per fragment, because most of the data is used in multiple fragments. Instead, we separate them by their concerns, for now, that's submission, tracing and settings. The ViewModels only consume their data over repositories which act as an abstraction layer, e.g. they consume data from the Shared Preferences or Android APIs.

Last but not least we are heavily using `includes` to avoid duplicate code all over the application. These `includes` can also be nested.

# Conventions

## View ID

> Effects all views in layouts, e.g. ConstraintLayout, Button, TextView

* Children inherit the parent name as a prefix, e.g. `prefix_card_headline_important` is nested in `prefix_card`
* Views first declare their type - except root elements, otherwise `prefix_card` would be `prefix_constraint_card` and then declare what they do, e.g. `prefix_body_information`
  * type hasn't to be a standard Android widget, your type also could be `card`
* The two wrapper fragments (ScrollView and ConstraintLayout) don't have IDs
* Elements can be accessed over the binding property, you can take `MainFragment` as an example, e.g. `binding.prefixCardButtonEnterTan`

```xml
<ConstraintLayout
    android:id="@+id/prefix_card">

    <TextView
        android:id="@+id/prefix_card_headline_important"/>

    <Button
        android:id="@+id/prefix_card_button_update"/>

</ConstraintLayout>

<TextView
    android:id="@+id/prefix_body_information"/>
```

# Layout Files

We distinguish between `fragment_`, which is used to display a screen and `include_` which is included in a fragment or an include to reuse coding. A `include_` can never be used standalone.

Create destinations and actions in `res/navigation/nav_graph` with the given features so that the naming is consistent.

### XML Layout

Create fundamental layout for your screen, use always a ConstraintLayout in a ScrollView to adapt responsively to different screen sizes. And wrap everything in `<layout>` if you need to interact with the views to auto-generate the corresponding binding classes. If needed add the required `viewModels` to `<data>`

```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools">

    <data>

        <import type="de.rki.coronawarnapp.util.formatter.FormatterSettingsHelper" />

        <variable
            name="tracingViewModel"
            type="de.rki.coronawarnapp.ui.viewmodel.TracingViewModel" />
    </data>

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:fillViewport="true"
        tools:context="de.rki.coronawarnapp.ui.main.MainFragment">

        <androidx.constraintlayout.widget.ConstraintLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content">

            <androidx.constraintlayout.widget.Guideline
                android:id="@+id/guideline_start"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                app:layout_constraintGuide_begin="@dimen/guideline_start" />

            <androidx.constraintlayout.widget.Guideline
                android:id="@+id/guideline_bottom"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:orientation="horizontal"
                app:layout_constraintGuide_end="@dimen/guideline_bottom" />

            <androidx.constraintlayout.widget.Guideline
                android:id="@+id/guideline_end"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                app:layout_constraintGuide_end="@dimen/guideline_end" />

            <androidx.constraintlayout.widget.Guideline
                android:id="@+id/guideline_top"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:orientation="horizontal"
                app:layout_constraintGuide_begin="@dimen/guideline_top" />

        </androidx.constraintlayout.widget.ConstraintLayout>

    </ScrollView>
</layout>
```

### Kotlin Class

TODO to remove bullet points
* Include bindings and if needed `viewModels` in `onCreateView()`.
* onResume call refresh methods on viewmodel
* onViewCreated, set clicklistener function which contains all clicklisteners
* extends BaseFragment, use doNaviagte

```kotlin
class MainFragment : BaseFragment() {

    companion object {
        private val TAG: String? = MainFragment::class.simpleName
    }

    private val tracingViewModel: TracingViewModel by activityViewModels()
    private lateinit var binding: FragmentMainBinding

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        binding = FragmentMainBinding.inflate(inflater)
        binding.tracingViewModel = tracingViewModel
        binding.lifecycleOwner = this
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        setButtonOnClickListener()
    }

    override fun onResume() {
        super.onResume()
        // refresh required data
        tracingViewModel.refreshRiskLevel()
    }

    private fun setButtonOnClickListener() {
        binding.mainTracing.setOnClickListener {
            doNavigate(MainFragmentDirections.actionMainFragmentToTracingActiveFragment())
        }
    }
}
```

## Strings

Every string has to be in the `strings.xml` (except strings for logging). This allows us to use the built-in localisation functionality from Android, so the language will be set depending on the OS language.

String IDs are always prefixed by the corresponding screen. To make it easier for developers and translators we decided to put also the meaning of a string in die ID, for now we have the following conventions:

* `_title`: the largest font on a fragment at the top
* `_headline`: second largest font, used to for a few words
* `_subtitle`: bold font, maximum the length of one sentence
* `_body`: default font for continuous text
* `_body_emphasized`: same behavior like body, just emphasized
* `_button`: text on a button

Examples:

```xml
<string name="onboarding_title">Onboarding</string>
<string name="onboarding_tracing_headline">Wie Sie die Risikoerkennung ermöglichen</string>
<string name="onboarding_tracing_subtitle">@string/lorem_ipsum</string>
<string name="onboarding_tracing_body">@string/lorem_ipsum</string>
<string name="onboarding_tracing_body_emphasized">@string/lorem_ipsum</string>
<string name="onboarding_tracing_dialog_headline">Berechtigung</string>
```

### Non Translatable Strings

Use the `id` attribute to describe what isn't translatable. The `id` isn't used in the coding.

Basic example - string which is used in the preferences
```xml
<string name="preference_ow_completed">
    <xliff:g id="preference_ow_completed">preference_onboarding_completed</xliff:g>
</string>
```

Large example - multiline share message
```xml
<string name="ma_share_message">
    Erzähle es jedem!<xliff:g id="line_break">\n</xliff:g>
    <xliff:g id="hashtag">#</xliff:g>zusammenDieKurveAbflachen<xliff:g id="line_break">\n</xliff:g>
    Play Store (Android): <xliff:g id="link_play_store">https://play.google.com/</xliff:g><xliff:g id="line_break">\n</xliff:g>
    App Store (iOS): <xliff:g id="link_app_store">https://www.apple.com/ios/app-store/</xliff:g><xliff:g id="line_break">\n</xliff:g>
</string>

```

## Dimensions

Define generic `dimen` on top of the file and prefix for what they are used. Before adding a new `dimen` check if there is already a defined `dimen` just in a new context.

```xml
<dimen name="button_padding_start_end">24dp</dimen>
<dimen name="guideline_start">24dp</dimen>
```

If you have `dimen` which are only used in one layout follow the example above and prefix it with the corresponding fragment.

## Colors

Check if a color already exists. If not, add it as a meaningful color, e.g. don't use `colorRed` when you want to add a color which signals something like danger or warning, call it `colorDanger`. If this color should be used declare a new text color using the newly created color as a dependency. 
The variables are in [camel case](https://en.wikipedia.org/wiki/Camel_case), not [snake case](https://en.wikipedia.org/wiki/Snake_case) :)

```xml
<color name="textDanger">@color/colorDanger</color>
```

Do avoid duplicate coding in our drawables we decided to use [Color State Lists](https://developer.android.com/guide/topics/resources/color-list-resource) for every element which has different states.

Also we introduced `stable` colors, if a color is the same for the light and dark theme.

## Styles

Styles should be seen as a collection of `colors`, `dimens` and some stuff that isn't defined in them, e.g. the font weight or alignment. All values which could be in `colors` or `dimens` has to be there, no hard coded colors or dp-values allowed.

> Don't use left/right instead use start/end.

```xml
<style name="buttonPrimary" parent="@style/button">
    <item name="android:textColor">@color/textColorLight</item>
    <item name="android:backgroundTint">@color/button_primary</item>
</style>
```

Use the possibility to inherit styling, in the example above take the default Button design and customize it for our needs. With this approach you also can create variations of your own styles.

## Drawables

Where possible use Vector graphics, they scale and you can change the tint over the styling options.

Use `ic_` for svg assets, if it's an icon that's fine. But if it's more like an illustration which can be found in the headers also include illustration in the name. If it's just a native drawable name it like the place where it's used or choose a generic one. 

Examples:

* `ic_onboarding_illustration_notification.xml`
* `ic_main_share.xml`
* `button.xml`
* `circle.xml`

## Formatter

We use formatters for all the data which has to be changed in the bindings in the layout files. The formatters are also separated by concerns. And we have one generic formatter which can be used for basic formatting or directly in the layout files.

E.g. generic formatters:
* formatDrawable()
* formatColor()
* formatVisibility()
* formatVisibilityText()
* formatText()