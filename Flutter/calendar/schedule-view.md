---
layout: post
title: Schedule View in Flutter Event Calendar | Syncfusion
description: Step-by-step guide to control schedule view in Syncfusion Flutter Event Calendar—display appointments, customize headers, and key features.
platform: flutter
control: SfCalendar
documentation: ug
---

# Flutter Event Calendar Schedule View (SfCalendar)

The `schedule` view of SfCalendar shows a list of scheduled appointments grouped by week, between min and max dates, by default displaying the appointments from the current date. If the [dataSource](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/dataSource.html) property of [SfCalendar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar-class.html) is null then the schedule view will display the month, week, and date headers alone in the view.

The schedule view displays two different UIs for mobile and web. For mobile, it will display the month header, week header, and date header, but for the web, it will display the appointments alone in the view.

![Schedule view in Flutter Event Calendar](images/scheduleview/Schedule-view.png)

>**NOTE** 
* If the web view width is less than `767`, the Flutter Event Calendar will render the mobile schedule UI for the web.

## Appointment item height
You can customize the height of an appointment in a schedule view by using the [appointmentItemHeight](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings/appointmentItemHeight.html) property of [ScheduleViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings-class.html).

{% tabs %}
{% highlight dart hl_lines="17" %}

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
          scheduleViewSettings: const ScheduleViewSettings(
            appointmentItemHeight: 70,
          ),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Schedule view appointment height customization](images/scheduleview/Schedule_view_appointment_height.png)

### Set different appointment heights

To set different heights for appointments in the schedule view, use the `appointmentItemHeightCallback` property of [ScheduleViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings-class.html). The callback receives a `ScheduleAppointmentHeightDetails` object, which provides the appointment, its date, and whether it is all-day or spans multiple dates.

Return a finite, positive value to set the appointment height. Return `null` to use the height specified by `appointmentItemHeight`. In the following example, the detailed appointment height changes as you move the slider.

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
  final DateTime _today = DateTime.now();
  double _detailedAppointmentHeight = 112;
  late final _AppointmentDataSource _dataSource =
      _AppointmentDataSource(_getAppointments());

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Column(
          children: <Widget>[
            Slider(
              min: 56,
              max: 160,
              divisions: 13,
              label: '${_detailedAppointmentHeight.round()}',
              value: _detailedAppointmentHeight,
              onChanged: (double value) {
                setState(() {
                  _detailedAppointmentHeight = value;
                });
              },
            ),
            Expanded(
              child: SfCalendar(
                view: CalendarView.schedule,
                dataSource: _dataSource,
                scheduleViewSettings: ScheduleViewSettings(
                  appointmentItemHeight: 70,
                  appointmentItemHeightCallback: _getAppointmentHeight,
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }

  double? _getAppointmentHeight(
    ScheduleAppointmentHeightDetails details,
  ) {
    if (details.isAllDay) {
      return 48;
    }

    if (details.isSpanned) {
      return 88;
    }

    switch (details.appointment.id) {
      case 'compact':
        return 56;
      case 'detailed':
        return _detailedAppointmentHeight;
      default:
        return null;
    }
  }

  List<Appointment> _getAppointments() {
    final DateTime morning =
        DateTime(_today.year, _today.month, _today.day, 9);

    return <Appointment>[
      Appointment(
        id: 'compact',
        startTime: morning,
        endTime: morning.add(const Duration(hours: 1)),
        subject: 'Compact appointment',
        color: Colors.green,
      ),
      Appointment(
        id: 'detailed',
        startTime: morning.add(const Duration(hours: 2)),
        endTime: morning.add(const Duration(hours: 3)),
        subject: 'Detailed appointment',
        color: Colors.blue,
      ),
      Appointment(
        id: 'all-day',
        startTime: DateTime(_today.year, _today.month, _today.day),
        endTime: DateTime(_today.year, _today.month, _today.day, 23, 59),
        subject: 'All-day appointment',
        color: Colors.orange,
        isAllDay: true,
      ),
      Appointment(
        id: 'spanned',
        startTime: morning.add(const Duration(hours: 8)),
        endTime: morning.add(const Duration(days: 1, hours: 1)),
        subject: 'Appointment spanning two dates',
        color: Colors.red,
      ),
      Appointment(
        id: 'fallback',
        startTime: morning.add(const Duration(hours: 4)),
        endTime: morning.add(const Duration(hours: 5)),
        subject: 'Appointment using the default height',
        color: Colors.purple,
      ),
    ];
  }
}

class _AppointmentDataSource extends CalendarDataSource {
  _AppointmentDataSource(List<Appointment> appointments) {
    this.appointments = appointments;
  }
}

{% endhighlight %}
{% endtabs %}

For a custom data source, override `getId` to provide each custom appointment’s ID. The callback can then use `details.appointment.id` for height lookups. You can also inspect `details.sourceAppointment` to determine the height from fields in the original custom object. See [Appointments](appointments.md) for information about mapping custom appointment data.

The callback applies to the schedule view. If values used by the callback change, rebuild the calendar with the updated callback state so the appointment heights are refreshed. Returning `null` uses the configured `appointmentItemHeight` behavior.

![Schedule view dynamic height customization](images/scheduleview/Schedule_view_dynamic_appointment_height.png)

## Hide empty weeks
You can hide the weeks that do not have an appointment on it in schedule view, by using the [hideEmptyScheduleWeek](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings/hideEmptyScheduleWeek.html) property of [ScheduleViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings-class.html).

{% tabs %}
{% highlight dart hl_lines="17" %}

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
          scheduleViewSettings: const ScheduleViewSettings(
            hideEmptyScheduleWeek: true,
          ),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Schedule view hide empty agenda weeks](images/scheduleview/Schedule_view_hide-empty_week.png)

## Appointment text customization
The appointment text style of schedule view can be customized by using the [appointmentTextStyle](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings/appointmentTextStyle.html) property of [ScheduleViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings-class.html).

{% tabs %}
{% highlight dart hl_lines="17 18" %}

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
          scheduleViewSettings: const ScheduleViewSettings(
              appointmentTextStyle: TextStyle(
                  fontSize: 12, fontWeight: FontWeight.w500, color: Colors.lime)),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Schedule view appointment customization](images/scheduleview/Schedule_view_appointment.png)

## Day header customization
The day header can be customized by using the [dayHeaderSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings/dayHeaderSettings.html) property of [ScheduleViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings-class.html). 

The [DayHeaderSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/DayHeaderSettings-class.html) contains the properties to customize the day format, width, day text style, and date text style of the day header by using the [dayFormat](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/DayHeaderSettings/dayFormat.html), [width](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/DayHeaderSettings/width.html), [dayTextStyle](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/DayHeaderSettings/dayTextStyle.html), and [dateTextStyle](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/DayHeaderSettings/dateTextStyle.html) of [DayHeaderSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/DayHeaderSettings-class.html).

{% tabs %}
{% highlight dart hl_lines="17 18 19 20 21 22 23 24 25 26 27 28 29" %}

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
          scheduleViewSettings: const ScheduleViewSettings(
              dayHeaderSettings: DayHeaderSettings(
                  dayFormat: 'EEEE',
                  width: 70,
                  dayTextStyle: TextStyle(
                    fontSize: 10,
                    fontWeight: FontWeight.w300,
                    color: Colors.red,
                  ),
                  dateTextStyle: TextStyle(
                    fontSize: 20,
                    fontWeight: FontWeight.w300,
                    color: Colors.red,
                  ))),
        ),
      ),
    );
  }

{% endhighlight %}
{% endtabs %}

![Schedule view day header customization](images/scheduleview/Schedule_view_day_header.png)

## Week header customization
The week header can be customized by using the [weekHeaderSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings/weekHeaderSettings.html) property of [ScheduleViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings-class.html). 

The [WeekHeaderSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/WeekHeaderSettings-class.html) contains the properties to customize the start and end date format, height, Text alignment, background color, and week text style of the week header by using the [startDateFormat](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/WeekHeaderSettings/startDateFormat.html), [endDateFormat](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/WeekHeaderSettings/endDateFormat.html), [height](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/WeekHeaderSettings/height.html), [textAlign](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/WeekHeaderSettings/textAlign.html), [backgroundColor](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/WeekHeaderSettings/backgroundColor.html), and [weekTextStyle](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/WeekHeaderSettings/weekTextStyle.html) of `WeekHeaderSettings`.

{% tabs %}
{% highlight dart hl_lines="17 18 19 20 21 22 23 24 25 26 27" %}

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
          scheduleViewSettings: const ScheduleViewSettings(
              weekHeaderSettings: WeekHeaderSettings(
                  startDateFormat: 'dd MMM ',
                  endDateFormat: 'dd MMM, yy',
                  height: 50,
                  textAlign: TextAlign.center,
                  backgroundColor: Colors.red,
                  weekTextStyle: TextStyle(
                    color: Colors.white,
                    fontWeight: FontWeight.w400,
                    fontSize: 15,
                  ))),
        ),
      ),
    );
  }


{% endhighlight %}
{% endtabs %}

![Schedule view week header customization](images/scheduleview/Schedule_view_week_header.png)

## Month header customization
The month header can be customized by using the [monthHeaderSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings/monthHeaderSettings.html) property of [ScheduleViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ScheduleViewSettings-class.html). 

The [MonthHeaderSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/MonthHeaderSettings-class.html) contains the properties to customize the month format, height, text alignment, background color, and month text style of the month header by using the [monthFormat](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/MonthHeaderSettings/monthFormat.html), [height](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/MonthHeaderSettings/height.html), [textAlign](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/MonthHeaderSettings/textAlign.html), [backgroundColor](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/MonthHeaderSettings/backgroundColor.html), and [monthTextStyle](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/MonthHeaderSettings/monthTextStyle.html) of `MonthHeaderSettings`.

{% tabs %}
{% highlight dart hl_lines="17 18 19 20 21 22 23 24 25" %}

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
          scheduleViewSettings: const ScheduleViewSettings(
              monthHeaderSettings: MonthHeaderSettings(
                  monthFormat: 'MMMM, yyyy',
                  height: 100,
                  textAlign: TextAlign.left,
                  backgroundColor: Colors.green,
                  monthTextStyle: TextStyle(
                    color: Colors.red,
                    fontSize: 25,
                    fontWeight: FontWeight.w400))),
        ),
      ),
    );
  }

{% endhighlight %}
{% endtabs %}

![Schedule view month header customization](images/scheduleview/Schedule_view_month_header.png)

## See also

* [How do I view schedule in Flutter event calendar (SfCalendar)?](https://support.syncfusion.com/kb/article/10138/how-to-view-schedule-in-the-flutter-calendar)
* [How to customize the day, week, month header of Schedule view in the Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10710/how-to-customize-date-header-of-schedule-view-in-flutter-calendar)
* [How to customize the schedule view month header using builder in Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10399/how-to-customize-schedule-view-month-header-builder-in-flutter-calendar)
* [How to customize the appointment height in schedule view of the Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10650/how-to-customize-the-appointment-height-in-schedule-view-of-the-flutter-calendar)
