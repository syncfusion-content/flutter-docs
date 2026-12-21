---
layout: post
title: Headers in Flutter DateRangePicker | Syncfusion®
description: Learn about header customization in Syncfusion® Flutter DateRangePicker (SfDateRangePicker), including header styles, view headers, and day formats.
platform: flutter
control: SfDateRangePicker
documentation: ug
---

# Headers in Flutter Date Range Picker (SfDateRangePicker)

You can customize the header of the Flutter Date Range Picker using the [headerStyle](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker/headerStyle.html) and [headerHeight](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker/headerHeight.html) properties in date range picker.

## Customize the header height

You can customize the height of the header of [SfDateRangePicker](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker-class.html) by using the [headerHeight](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker/headerHeight.html) property.

{% tabs %}
{% highlight dart hl_lines="6" %}

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SfDateRangePicker(
        view: DateRangePickerView.month,
        headerHeight: 100,
      ),
    );
  }

{% endhighlight %}
{% endtabs %}

![Header height Date Range Picker](images/headers/headerheight.png)

## Header appearance

You can customize the header style of the [SfDateRangePicker](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker-class.html) by using the [backgroundColor](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerHeaderStyle/backgroundColor.html), [textStyle](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerHeaderStyle/textStyle.html), and [textAlign](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerHeaderStyle/textAlign.html) properties of [DateRangePickerHeaderStyle](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerHeaderStyle-class.html).

{% tabs %}
{% highlight dart hl_lines="6 7 8 9 10 11 12 13 14" %}

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SfDateRangePicker(
        view: DateRangePickerView.month,
        headerStyle: DateRangePickerHeaderStyle(
          backgroundColor: Color(0xFF7fcd91),
          textAlign: TextAlign.center,
          textStyle: TextStyle(
            fontStyle: FontStyle.normal,
            fontSize: 25,
            letterSpacing: 5,
            color: Color(0xFFffeaea),
          ),
      ),
    ),
  );
}

{% endhighlight %}
{% endtabs %}

![Header appearance Date Range Picker](images/headers/headerappearance.png)

## Sticky header

By default, the header (the title of the current month, year, decade, or century view) stays at the top of the picker while you scroll. You can let the header scroll along with its view by setting the [enableStickyHeader]() property to `false`.

This behavior applies when the picker scrolls vertically, so set the [navigationMode](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker/navigationMode.html) property to `DateRangePickerNavigationMode.scroll` and the [navigationDirection](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker/navigationDirection.html) property to `DateRangePickerNavigationDirection.vertical`. In other navigation modes and directions, the header is not affected. The weekday row always stays fixed at the top. [SfHijriDateRangePicker](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfHijriDateRangePicker-class.html) supports the same property for its month, year, and decade views.

{% tabs %}
{% highlight dart hl_lines="7 8 9" %}

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SfDateRangePicker(
        view: DateRangePickerView.month,
        headerStyle: const DateRangePickerHeaderStyle(
        backgroundColor: Color(0xFF7fcd91),
        textStyle: TextStyle(color: Colors.white),
        textAlign: TextAlign.center,
        ),
        navigationMode: DateRangePickerNavigationMode.scroll,
        navigationDirection: DateRangePickerNavigationDirection.vertical,
        enableStickyHeader: false,
      ),
    );
  }

{% endhighlight %}
{% endtabs %}

<table>
  <tr>
    <td align="center">
      <strong>enableStickyHeader: false</strong><br>
      <img src="images/headers/non-sticky-header.png" alt="Date Range Picker with enableStickyHeader set to false" width="100%">
    </td>
    <td align="center">
      <strong>enableStickyHeader: true</strong><br>
      <img src="images/headers/sticky-header.png" alt="Date Range Picker with enableStickyHeader set to true" width="100%">
    </td>
  </tr>
</table>

## View header

You can customize the view header of the [SfDateRangePicker](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker-class.html) using the [viewHeaderHeight](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerMonthViewSettings/viewHeaderHeight.html) and [viewHeaderStyle](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerMonthViewSettings/viewHeaderStyle.html) properties of [DateRangePickerMonthViewSettings](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerMonthViewSettings-class.html).

### Customize view header height

You can customize the view header height of [SfDateRangePicker](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker-class.html) using the [viewHeaderHeight](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerMonthViewSettings/viewHeaderHeight.html) property of [DateRangePickerMonthViewSettings](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerMonthViewSettings-class.html).

{% tabs %}
{% highlight dart hl_lines="6 7" %}

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SfDateRangePicker(
        view: DateRangePickerView.month,
        monthViewSettings: DateRangePickerMonthViewSettings(
          viewHeaderHeight: 100,
        ),
      ),
    );
  }

{% endhighlight %}
{% endtabs %}

![View Header height Date Range Picker](images/headers/viewheaderheight.png)

### View header appearance

You can customize the view header style of [SfDateRangePicker](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker-class.html) by using the [backgroundColor](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerViewHeaderStyle/backgroundColor.html), [textStyle](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerViewHeaderStyle/textStyle.html) properties of [DateRangePickerViewHeaderStyle](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerViewHeaderStyle-class.html).

{% tabs %}
{% highlight dart hl_lines="7 8 9" %}

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SfDateRangePicker(
        view: DateRangePickerView.month,
        monthViewSettings: DateRangePickerMonthViewSettings(
          viewHeaderStyle: DateRangePickerViewHeaderStyle(
            backgroundColor: Color(0xFF7fcd91),
            textStyle: TextStyle(fontSize: 20, letterSpacing: 5),
          ),
        ),
      ),
    );
  }

{% endhighlight %}
{% endtabs %}

![View Header appearance Date Range Picker](images/headers/viewheaderappearance.png)

### View header day format

You can customize the view header of [SfDateRangePicker](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/SfDateRangePicker-class.html) by using the [dayFormat](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerMonthViewSettings/dayFormat.html) property of [DateRangePickerMonthViewSettings](https://pub.dev/documentation/syncfusion_flutter_datepicker/latest/datepicker/DateRangePickerMonthViewSettings-class.html).

{% tabs %}
{% highlight dart hl_lines="6" %}

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SfDateRangePicker(
        view: DateRangePickerView.month,
        monthViewSettings: DateRangePickerMonthViewSettings(dayFormat: 'EEE'),
      ),
    );
  }

{% endhighlight %}
{% endtabs %}

![View Header format Date Range Picker](images/headers/viewheaderformat.png)

## See also

* [How to replace the view header with the custom widget in Flutter date range picker (SfDateRangePicker)](https://support.syncfusion.com/kb/article/10526/how-to-replace-view-header-with-custom-widget-in-flutter-date-range-picker)
* [How to restrict the year view navigation while tapping header of the Flutter date range picker (SfDateRangePicker)](https://support.syncfusion.com/kb/article/10509/how-to-restrict-the-year-view-navigation-while-tapping-header-of-the-flutter-date-range-picker-sfdaterangepicker)
* [How to customize the header in Flutter multi date range picker (SfDateRangePicker)?](https://support.syncfusion.com/kb/article/10373/how-to-customize-the-header-in-the-flutter-multi-date-range-picker-sfdaterangepicker)
* [How to style a header in the Flutter date range picker (SfDateRangePicker)](https://support.syncfusion.com/kb/article/10831/how-to-style-a-header-in-the-flutter-date-range-picker-sfdaterangepicker)
* [How to select all days when clicking on the day header in the Flutter date range picker (SfDateRangePicker)](https://support.syncfusion.com/kb/article/10731/how-to-select-all-days-when-clicking-on-the-day-header-in-the-flutter-date-range-picker-sfdaterangepicker)
