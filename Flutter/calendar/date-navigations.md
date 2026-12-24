---
layout: post
title: Date Navigations in Flutter Event Calendar | Syncfusion
description: Step-by-step guide to control date navigation in Syncfusion Flutter Event Calendar—restrict date range, programmatically navigate, and key features.
platform: flutter
control: SfCalendar
documentation: ug
---

# Flutter Event Calendar Date Navigations (SfCalendar)

## Range for visible dates
Visible dates can be restricted between certain range of dates, using [minDate](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/minDate.html) and [maxDate](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/maxDate.html) properties in [SfCalendar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar-class.html). It is applicable in all the schedule views.

### Minimum display date
[minDate](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/minDate.html) will restrict backward date navigation, and you cannot swipe the control using touch gesture beyond the min date range.

{% tabs %}
{% highlight dart hl_lines="16" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatelessWidget {
  const CalendarApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.month,
          minDate: DateTime(2020, 03, 05, 10, 0, 0),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

### Maximum display date
[maxDate](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/maxDate.html) will restrict forward date navigation, and you cannot swipe the control using touch gesture beyond the max date range.

{% tabs %}
{% highlight dart hl_lines="16" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatelessWidget {
  const CalendarApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.month,
          maxDate: DateTime(2020, 03, 25, 10, 0, 0),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![MinMaxDate Flutter Event Calendar](images/date-navigation/minmaxdate.png)

![minDate and maxDate](images/date-navigation/min-maxDate.png) 

>**NOTE**
* The timeslot falls beyond the minimum or maximum date-time will be disabled, and the user interaction was restricted in the timeslot views.


## Programmatic date navigation
You can programmatically navigate dates in the Flutter Event Calendar widget by using the [displayDate](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/displayDate.html) property of [CalendarController](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController-class.html).

{% tabs %}
{% highlight dart hl_lines="3 12 22" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatefulWidget {
  const CalendarApp({super.key});

  @override
  State<CalendarApp> createState() => _CalendarAppState();
}

class _CalendarAppState extends State<CalendarApp> {
  final CalendarController _calendarController = CalendarController();

  @override
  void initState() {
    _calendarController.displayDate = DateTime(2022, 02, 05);
    super.initState();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.month,
          controller: _calendarController,
        ),
      ),
    );
  }
}
 
{% endhighlight %}
{% endtabs %}

## Programmatic date selection
You can programmatically select the dates in the Flutter Event Calendar widget by [selectedDate](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/selectedDate.html) property of [CalendarController](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController-class.html).

{% tabs %}
{% highlight dart hl_lines="3 12 22" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatefulWidget {
  const CalendarApp({super.key});

  @override
  State<CalendarApp> createState() => _CalendarAppState();
}

class _CalendarAppState extends State<CalendarApp> {
  final CalendarController _calendarController = CalendarController();

  @override
  void initState() {
    _calendarController.selectedDate = DateTime(2020, 04, 10);
    super.initState();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.month,
          controller: _calendarController,
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

## Programmatically change to adjacent dates
By default, the date can be navigated to next and previous views using touch gesture, by swiping the control from right to left and left to right direction. The view can be also changed programmatically using the [forward](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/forward.html) and [backward](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/backward.html) methods available in [CalendarController](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController-class.html).

### Forward
You can use the [forward](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/forward.html) method of [CalendarController](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController-class.html) for viewing the next immediate visible dates in the [SfCalendar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar-class.html). It will move to next month if the calendar view is month, similarly it will move to next week for week view and next day for day view.

{% tabs %}
{% highlight dart hl_lines="3 14 21" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatefulWidget {
  const CalendarApp({super.key});

  @override
  State<CalendarApp> createState() => _CalendarAppState();
}

class _CalendarAppState extends State<CalendarApp> {
  final CalendarController _calendarController = CalendarController();
  
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Calendar Demo'),
          actions: <Widget>[
            IconButton(icon: const Icon(Icons.arrow_forward),
              onPressed: () {
                _calendarController.forward!();
              },
            ),
          ],
        ),
        body: SfCalendar(
          view: CalendarView.month,
          controller: _calendarController,
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

### Backward
You can use the [backward](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/backward.html) method of `controller` for viewing the previous immediate visible dates in the [SfCalendar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar-class.html). It will move to previous month if the calendar view is month, similarly it will move to previous week for week view and previous day for day view.

{% tabs %}
{% highlight dart hl_lines="3 15 22" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatefulWidget {
  const CalendarApp({super.key});

  @override
  State<CalendarApp> createState() => _CalendarAppState();
}

class _CalendarAppState extends State<CalendarApp> {
  final CalendarController _calendarController = CalendarController();

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Calendar Demo'),
          actions: <Widget>[
            IconButton(
              icon: const Icon(Icons.arrow_back),
              onPressed: () {
                _calendarController.backward!();
              },
            ),
          ],
        ),
        body: SfCalendar(
          view: CalendarView.month,
          controller: _calendarController,
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

## Show date picker
You can enable the date picker for the Flutter Event Calendar by using the [showDatePickerButton](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/showDatePickerButton.html) property, which displays the date picker in the header view. It allows you to quickly navigate to the different calendar views.

{% tabs %}
{% highlight dart hl_lines="15" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatelessWidget {
  const CalendarApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.month,
          showDatePickerButton: true,
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Show date picker](images/date-navigation/show_date_picker.png)

To know more about how to customize the Date Picker's appearance in the Flutter Calendar, you can watch this video.

<style>#flutterCalendarVideoTutorial{width : 90% !important; height: 300px !important }</style>
<iframe id='flutterCalendarVideoTutorial' src='https://www.youtube.com/embed/f16Mvv6_88g'></iframe>

## Show today button
You can enable the today button by using the [showTodayButton](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/showTodayButton.html) property in the Flutter Event Calendar, which displays the today button in the header view. It allows you to quickly navigate from the current view to the today's view.

{% tabs %}
{% highlight dart hl_lines="15" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatelessWidget {
  const CalendarApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.month,
          showTodayButton: true,
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

## Allow view navigation
You can quickly navigate to the day view by a tap on the month cell and view header of the calendar views by using the [allowViewNavigation](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/allowViewNavigation.html) property of the Flutter Event Calendar.


{% tabs %}
{% highlight dart hl_lines="15" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatelessWidget {
  const CalendarApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.month,
          allowViewNavigation: true,
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Allow view navigation](images/date-navigation/allow_view_navigation.gif)

## Allowed views
You can quickly navigate to the different calendar views by using the [allowedViews](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/allowedViews.html) property in the [SfCalendar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar-class.html). The views set to this property will display as a view button in the header view of the Flutter Event Calendar. This UI will be responsive as showing more icons in the mobile view and will be updated based on the browser size change.

{% tabs %}
{% highlight dart hl_lines="15 16 17 18 19 20 21 22" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatelessWidget {
  const CalendarApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.month,
          allowedViews: <CalendarView>[
            CalendarView.day,
            CalendarView.week,
            CalendarView.workWeek,
            CalendarView.month,
            CalendarView.schedule
          ],
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Allowed views](images/date-navigation/allowed_views.png)

## View navigation mode

You can customize the swipe interaction of SfCalendar by using the [viewNavigationMode](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/viewNavigationMode.html). You can allow or restrict switching to the previous or next views using the swipe interaction of SfCalendar. By default, the view navigation mode is set to [viewNavigationMode.snap](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ViewNavigationMode.html).

{% tabs %}
{% highlight dart hl_lines="16" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatelessWidget {
  const CalendarApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.day,
          viewNavigationMode: ViewNavigationMode.snap,
        ),
      ),
    );
  }

{% endhighlight %}
{% endtabs %}

>**NOTE**
* Not applicable when the view is set to schedule. 
* It will not impact scrolling timeslot views, [forward](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/forward.html), [backward](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/backward.html), and [showNavigationArrow](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/showNavigationArrow.html).

## Control the scroll position

You can read and change the scroll position of the calendar's main content with the [scrollController](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/scrollController.html) property of `SfCalendar`. Create a [ScrollController](https://api.flutter.dev/flutter/widgets/ScrollController-class.html) in your app and pass it to the calendar. You can then listen to scroll changes, move the calendar with `jumpTo` or `animateTo`, and keep two calendars scrolled together.

The controller is attached to the scrollable of the active view:

* **Schedule:** the schedule list.
* **Day, week and work week:** the vertical time slots.
* **Timeline day, timeline week, timeline work week and timeline month:** the horizontal timeline.
* **Month:** the month agenda list, when [showAgenda](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/MonthViewSettings/showAgenda.html) is set to true. The agenda is shown only while a date is selected, so the controller is attached only then. Without the agenda, the month grid is not controlled; use the [date navigation](#programmatic-date-navigation) APIs instead.

When you change the view, the controller moves to the new view's scrollable. Switching between day, week and work week keeps the offset, because these views share the same time slots. Switching to or from schedule, a timeline view or month starts at offset `0`. A scroll controller does not notify its listeners when it is attached to another view, so read the offset again after a view change.

The following example moves the day view to the bottom when the button is pressed, and prints the offset as the calendar scrolls.

{% tabs %}
{% highlight dart %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatefulWidget {
  const CalendarApp({super.key});

  @override
  State<CalendarApp> createState() => _CalendarAppState();
}

class _CalendarAppState extends State<CalendarApp> {
  final ScrollController _scrollController = ScrollController();

  @override
  void initState() {
    super.initState();
    _scrollController.addListener(_onScroll);
  }

  @override
  void dispose() {
    _scrollController.removeListener(_onScroll);
    _scrollController.dispose();
    super.dispose();
  }

  void _onScroll() {
    debugPrint('Offset: ${_scrollController.offset}');
  }

  void _scrollToBottom() {
    if (!_scrollController.hasClients) {
      return;
    }
    _scrollController.animateTo(
      _scrollController.position.maxScrollExtent,
      duration: const Duration(milliseconds: 300),
      curve: Curves.easeInOut,
    );
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Scroll controller'),
          actions: <Widget>[
            IconButton(
              icon: const Icon(Icons.vertical_align_bottom),
              onPressed: _scrollToBottom,
            ),
          ],
        ),
        body: SfCalendar(
          view: CalendarView.day,
          scrollController: _scrollController,
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

To keep two calendars scrolled together, give each calendar its own controller. Listen to one controller and move the other to the same offset, limited to the other calendar's `minScrollExtent` and `maxScrollExtent`. The flag stops the two listeners from moving each other in a loop.

{% tabs %}
{% highlight dart %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

void main() {
  runApp(const CalendarApp());
}

class CalendarApp extends StatefulWidget {
  const CalendarApp({super.key});

  @override
  State<CalendarApp> createState() => _CalendarAppState();
}

class _CalendarAppState extends State<CalendarApp> {
  final ScrollController _firstController = ScrollController();
  final ScrollController _secondController = ScrollController();
  bool _isSyncing = false;

  @override
  void initState() {
    super.initState();
    _firstController.addListener(
      () => _sync(_firstController, _secondController),
    );
    _secondController.addListener(
      () => _sync(_secondController, _firstController),
    );
  }

  @override
  void dispose() {
    _firstController.dispose();
    _secondController.dispose();
    super.dispose();
  }

  void _sync(ScrollController source, ScrollController target) {
    if (_isSyncing || !source.hasClients || !target.hasClients) {
      return;
    }
    _isSyncing = true;
    final ScrollPosition position = target.position;
    target.jumpTo(
      source.offset.clamp(position.minScrollExtent, position.maxScrollExtent),
    );
    _isSyncing = false;
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Row(
          children: <Widget>[
            Expanded(
              child: SfCalendar(
                view: CalendarView.week,
                scrollController: _firstController,
              ),
            ),
            Expanded(
              child: SfCalendar(
                view: CalendarView.week,
                scrollController: _secondController,
              ),
            ),
          ],
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

>**NOTE**
* One `ScrollController` can belong to one `SfCalendar` only. Sharing one controller between two calendars is not supported.
* The calendar does not dispose the controller you pass. Remove your listeners and dispose the controller in your state's `dispose` method.
* Check `hasClients` before you read `offset` or `position`. Both throw when no scrollable of the calendar is attached, for example in a month grid without the agenda.

## See also

* [How to programmatically select the dates in the Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10506/how-to-programmatically-select-the-dates-in-the-flutter-calendar)
* [How to programmatically navigate to the adjacent dates in the Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/11197/how-to-programmatically-navigate-to-the-adjacent-dates-in-the-flutter-calendar)
* [How to programmatically navigate to the date in the Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10603/how-to-programmatically-navigate-to-the-date-in-the-flutter-event-calendar-sfcalendar)
* [How to do programmatic navigation using Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10631/how-to-do-programmatic-navigation-using-flutter-calendar)	
* [How to restrict the visible date ranges in the Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10740/how-to-restrict-the-visible-date-ranges-in-the-flutter-calendar)
* [How to do date navigations easily with Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10478/how-to-do-date-navigations-easily-with-flutter-calendar)
* [How to integrate event calendar (SfCalendar) with date picker (SfDateRangePicker) in Flutter](https://support.syncfusion.com/kb/article/10553/how-to-integrate-event-calendar-sfcalendar-with-date-picker-sfdaterangepicker-in-flutter)