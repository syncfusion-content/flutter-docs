---
layout: post
title: Callbacks in Flutter Event Calendar | Syncfusion
description: Step-by-step guide to handle callbacks in Syncfusion Flutter Event Calendar—respond to view changes, taps, long press, and key features.
platform: flutter
control: SfCalendar
documentation: ug
---

# Flutter Event Calendar Callbacks (SfCalendar)

The Flutter Event Calendar supports the [ViewChangedCallback](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ViewChangedCallback.html), `ScheduleViewScrolledCallback` and [CalendarTapCallback](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTapCallback.html) to handle user interaction.

## View changed callback

The [onViewChanged](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/onViewChanged.html) callback triggers when the current view of Flutter Event Calendar changed, that is view swiped to previous/next view, or when the calendar view is switched to another view.

* [visibleDates](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ViewChangedDetails/visibleDates.html) - returns the current view visible dates collection.

{% tabs %}
{% highlight dart hl_lines="18 19 20" %}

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
        body: Container(
          child: SfCalendar(
            view: CalendarView.week,
            onViewChanged: (ViewChangedDetails details) {
              List<DateTime> dates = details.visibleDates;
            },
          ),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

>**NOTE**
* Initially, the `onViewChanged` callback would be triggered to load the appointment data on the basis of visible dates.

## Schedule view visible range callback

The [onScheduleViewScrolled](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/onScheduleViewScrolled.html) callback reports the visible date range and appointment occurrences in the schedule view. It is called when the visible dates change, and after the schedule view is laid out or re-entered. Set the calendar view to `CalendarView.schedule` to use this callback.

The callback provides a [ScheduleViewScrollDetails](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewScrollDetails-class.html) object with these properties:

* [visibleDates](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewScrollDetails/visibleDates.html) - returns the unique visible schedule dates in chronological order, clipped to the calendar’s `minDate` and `maxDate`.
* [appointments](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewScrollDetails/appointments.html) - returns the appointment occurrences currently rendered for those dates.

Both properties return non-null lists, which can be empty when there are no corresponding dates or appointments.

{% tabs %}
{% highlight dart hl_lines="15 16 17 18 19 20 22" %}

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
          view: CalendarView.schedule,
          onScheduleViewScrolled: (ScheduleViewScrollDetails details) {
            final List<DateTime> visibleDates = details.visibleDates;
            final List<dynamic> appointments = details.appointments;

            if (visibleDates.isNotEmpty) {
              debugPrint(
                'Visible schedule dates: ${visibleDates.first} - ${visibleDates.last}',
              );
            }
            debugPrint('Appointments in visible range: ${appointments.length}');
          },
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

>**NOTE**
* The callback is not called when scrolling within the same visible dates or when only appointment data changes.
* The callback does not load appointments automatically. Use the reported dates to retrieve any required data and update the calendar’s `dataSource`.
* The callback defaults to `null`; when it is not supplied, the visible-range calculation is disabled.

## Calendar tap callback

The [onTap](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/onTap.html) callback triggers whenever the Flutter Event Calendar is tapped.

* [date](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/date.html) - returns the selected date.
* [appointments](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/appointments.html) - returns the selected appointments.
* [targetElement](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/targetElement.html) - returns the element tapped.
* [resource](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/resource.html) - returns the tapped resource.

{% tabs %}
{% highlight dart hl_lines="18 19 20 21 22" %}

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
        body: Container(
          child: SfCalendar(
            view: CalendarView.week,
            onTap: (CalendarTapDetails details) {
              dynamic appointment = details.appointments;
              DateTime date = details.date!;
              CalendarElement element = details.targetElement;
            },
          ),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

>**NOTE**
* For recurrence appointment, the tap details will always return as `Appointment`, even for the custom business object.
* The [onTap](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/onTap.html) and [onLongPress](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/onLongPress.html) callbacks are not applicable for pop-ups like allowedViews and date picker in the header of the Flutter Event Calendar.

## Flutter Event Calendar details callback

Return details of the Flutter Event Calendar based on the given offset passed through an argument by using the [getCalendarDetailsAtOffset](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/getCalendarDetailsAtOffset.html) method.

* [date](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/date.html) - returns the date based on the given offset.
* [appointments](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/appointments.html) - returns the appointments based on the given offset.
* [targetElement](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/targetElement.html) - returns the Flutter Event Calendar element based on the given offset.
* [resource](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/resource.html) - returns the resource based on the given offset.

{% tabs %}
{% highlight dart hl_lines="6 7 8 9 10 11 12 13 14 15 16 19 21" %}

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
          body: MouseRegion(
            onHover: (PointerHoverEvent event) {
              CalendarDetails? details = _calendarController
                  .getCalendarDetailsAtOffset!(event.localPosition);
              if (details!.targetElement == CalendarElement.appointment) {
                dynamic appointments = details.appointments;
                final String subject =
                    details.appointments![0].subject.toString();
                final dynamic startTime = details.appointments![0].startTime;
                final dynamic endTime = details.appointments![0].endTime;
              }
            },
            child: SfCalendar(
              view: CalendarView.month,
              controller: _calendarController,
              dataSource: _getCalendarDataSource(),
            ),
          ),
        ),
  );
}

{% endhighlight %}
{% endtabs %}

## Long press callback
The [onLongPress](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/onLongPress.html) callback is called whenever the [SfCalendar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar-class.html) elements are long pressed on view.

The long-pressed date, appointments, and element details when the long-press action performed on element available in the [CalendarLongPressDetails](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarLongPressDetails-class.html).

* [date](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/date.html) - returns the long-pressed date.
* [appointments](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/appointments.html) - returns the long-pressed appointments.
* [targetElement](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/targetElement.html) - returns the long-pressed element in the Flutter Event Calendar.
* [resource](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarTouchDetails/resource.html) - returns the long-pressed resource in the Flutter Event Calendar.

{% tabs %}
{% highlight dart hl_lines="18 19 20 21 22" %}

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
        body: Container(
          child: SfCalendar(
            view: CalendarView.week,
            onLongPress: (CalendarLongPressDetails details) {
              DateTime date = details.date!;
              dynamic appointments = details.appointments;
              CalendarElement view = details.targetElement;
            },
          ),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

>**NOTE**
* For recurrence appointment, the long pressed details will always return as `Appointment`, even for the custom business object.

## See also
* [How to get visible dates details from the flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/9574/how-to-get-visible-dates-details-from-the-flutter-calendar)
* [How to get Datetime details while tapping the Flutter event calendar elements](https://support.syncfusion.com/kb/article/9611/how-to-get-datetime-details-while-tapping-the-flutter-calendar)
* [How to handle the long press action on date selection in the Flutter event calendar (SfCalendar)?](https://support.syncfusion.com/kb/article/10497/how-to-handle-the-long-press-action-on-date-selection-in-the-flutter-calendar)