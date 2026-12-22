---
layout: post
title: Resource view in the Flutter Event Calendar | Syncfusion
description: Step-by-step guide to control resource view in Syncfusion Flutter Event Calendar—add resources, customize appearance, and key features.
platform: flutter
control: SfCalendar
documentation: ug
---

# Flutter Event Calendar Resource View (SfCalendar)

The timeline resource grouping is a discrete view integrated into our Flutter Event Calendar widget that allows you to group the appointments based on the available resource in timeline views. Using this feature, you can group the appointments and time regions arranged in a row-wise order based on the allocated resource in the timeline views. This rich feature set includes customization and you can assign unique styles to the available resource view.

You can create a resource view by setting the [displayName](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarResource/displayName.html), [color](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarResource/color.html), [id](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarResource/id.html), and [image](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarResource/image.html) property of the [CalendarResource](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarResource-class.html).

{% tabs %}
{% highlight dart hl_lines="20" %}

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
          view: CalendarView.timelineWeek,
          dataSource: _getCalendarDataSource(),
        ),
      ),
    );
  }
}

_AppointmentDataSource _getCalendarDataSource() {
  List<Appointment> appointments = <Appointment>[];
  List<CalendarResource> resourceColl = <CalendarResource>[];
  resourceColl.add(CalendarResource(
    displayName: 'John',
    id: '0001',
    color: Colors.red,
  ));
  return _AppointmentDataSource(appointments, resourceColl);
}

class _AppointmentDataSource extends CalendarDataSource {
  _AppointmentDataSource(
      List<Appointment> source, List<CalendarResource> resourceColl) {
    appointments = source;
    resources = resourceColl;
  }
}

{% endhighlight %}
{% endtabs %}

You can add resources that can be assigned to the appointments and time regions using the [resources](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarDataSource/resources.html) property of [CalendarDataSource](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarDataSource-class.html).

{% tabs %}
{% highlight dart hl_lines="2 3" %}

/// Code fragment: assign `resourceColl` to the CalendarDataSource.
class _AppointmentDataSource extends CalendarDataSource {
  _AppointmentDataSource(
      List<Appointment> source, List<CalendarResource> resourceColl) {
    appointments = source;
    resources = resourceColl;
  }
}

{% endhighlight %}
{% endtabs %}

![Resource view](images/resourceview/resource-view.png)

## Assigning events for resources
You can associate resources to the appointments by adding `id` of a resource to the [resourceIds](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/Appointment/resourceIds.html) property of [Appointment](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/Appointment-class.html). The appointments will be displayed in the row associates with the resource in the Flutter Event Calendar timeline views.

{% tabs %}
{% highlight dart hl_lines="6" %}

import 'package:syncfusion_flutter_calendar/calendar.dart';

/// Code fragment: `appointments` is a List<Appointment>.
appointments.add(Appointment(
      startTime: DateTime(2020, 08, 25, 14, 0, 0),
      endTime: DateTime(2020, 08, 25, 14, 30, 0),
      subject: 'General Meeting',
      color: Colors.red,
      resourceIds: ['0000', '0001'],
    ));


{% endhighlight %}
{% endtabs %}

## Assigning custom business objects for resources
You can associate resources to custom business objects using the equivalent field of [resourceIds](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarDataSource/getResourceIds.html) in the custom business object class.

{% tabs %}
{% highlight dart hl_lines="3 5 8 9 10 11" %}

import 'package:syncfusion_flutter_calendar/calendar.dart';

class _AppointmentDataSource extends CalendarDataSource {
  _AppointmentDataSource(
      List<Appointment> source, List<CalendarResource> resourceColl) {
    appointments = source;
    resources = resourceColl;
  }

  @override
  List<Object> getResourceIds(int index) {
    return appointments![index].ids;
  }
}


{% endhighlight %}
{% endtabs %}

For more about custom appointments, refer to this [link](https://help.syncfusion.com/xamarin/scheduler/resource-view#assigning-custom-events-to-resources).

## Assigning time regions for resources
You can add time regions to the resources by adding `id` of the resource in the [resourceIds](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/TimeRegion/resourceIds.html) property of [TimeRegion](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/TimeRegion-class.html).

{% tabs %}
{% highlight dart hl_lines="8" %}

import 'package:flutter/material.dart';
import 'package:syncfusion_flutter_calendar/calendar.dart';

/// Code fragment: `_specialTimeRegions` is a List<TimeRegion>.
List<TimeRegion> _specialTimeRegions = <TimeRegion>[];
    _specialTimeRegions.add(TimeRegion(
        startTime: DateTime(2020, 08, 20, 13, 0, 0),
        endTime: DateTime(2020, 08, 20, 14, 0, 0),
        text: 'Lunch',
        color: Colors.green.withValues(alpha: 0.2),
        recurrenceRule: 'FREQ=DAILY;INTERVAL=1',
        resourceIds: <Object>['0001', '0001']));

{% endhighlight %}
{% endtabs %}

## Visible resource count
You can customize the number of visible resources in the current view using the [visibleResourceCount](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ResourceViewSettings/visibleResourceCount.html) property of [ResourceViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/resourceViewSettings.html) in the [SfCalendar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar-class.html). By default, the value of this property is set to ‘-1.’ 

{% tabs %}
{% highlight dart hl_lines="21" %}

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
  CalendarDataSource? _dataSource;

  @override
  void initState() {
    super.initState();
    _dataSource = _getCalendarDataSource();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
          body: SfCalendar(
        view: CalendarView.timelineWeek,
        dataSource: _dataSource,
        resourceViewSettings: const ResourceViewSettings(
          visibleResourceCount: 2,
        ),
    )),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Visible resource count](images/resourceview/visible_resource_count.png)

## Height and Width
You can customize the height or width of the resource view individually using the `height` and `width` properties of [ResourceViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ResourceViewSettings-class.html) in the [SfCalendar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar-class.html).

- **height** — Sets the height of each individual resource item. Use this when you want fixed control over row height.
- **width** — Sets the total width of the entire resource view panel. Use this when you want fixed control over panel width.
- **size** — Applies the same value to both the height and width of resource view. The `height` or `width` property takes first precedence over `size` property when given explicitly.
- **visibleResourceCount** — When `visibleResourceCount` is set (> 0), the calendar automatically calculates the height of each resource item based on the available space and the number of visible resources. In this case, an explicitly set `height` value is ignored.

{% tabs %}
{% highlight dart hl_lines="21 22 23 24 25 26" %}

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
  CalendarDataSource? _dataSource;

  @override
  void initState() {
    super.initState();
    _dataSource = _getCalendarDataSource();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
          body: SfCalendar(
        view: CalendarView.timelineWeek,
        dataSource: _dataSource,
        resourceViewSettings: const ResourceViewSettings(
          height: 100,
          width: 250,
          // size: 120,          // used only when `width` is not provided
          // visibleResourceCount: 2, // when set, determines row height instead of `height`
        ),
    )),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![height and width](images/resourceview/height_width.png)

## Customization
### Show avatar
You can disable the user profile image and the circle representation of the resource by setting `false` to the [showAvatar](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ResourceViewSettings/showAvatar.html) property available in the [ResourceViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ResourceViewSettings-class.html). This will display each resource with a resource name and the color assigned to the resource. 

{% tabs %}
{% highlight dart hl_lines="20" %}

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
  CalendarDataSource? _dataSource;

  @override
  void initState() {
    super.initState();
    _dataSource = _getCalendarDataSource();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.timelineWeek,
          dataSource: _dataSource,
          resourceViewSettings: const ResourceViewSettings(showAvatar: false),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Show avatar](images/resourceview/show_avatar.png)

### Display name text style
The display name text style for the resource view can be customized by setting an appropriate text style to the [displayNameTextStyle](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ResourceViewSettings/displayNameTextStyle.html) property available in the [ResourceViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/resourceViewSettings.html).
{% tabs %}
{% highlight dart hl_lines="21 22 23 24" %}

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
  CalendarDataSource? _dataSource;

  @override
  void initState() {
    super.initState();
    _dataSource = _getCalendarDataSource();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.timelineWeek,
          dataSource: _dataSource,
          resourceViewSettings: const ResourceViewSettings(
              displayNameTextStyle: TextStyle(
                  fontSize: 11,
                  color: Colors.redAccent,
                  fontStyle: FontStyle.italic)),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Display name text style](images/resourceview/display_name_text_style.png)

### Resource panel size
You can customize the size of the panel that displays the resource views in the Flutter Event Calendar by setting an appropriate value to the [size](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ResourceViewSettings/size.html) property available in the [ResourceViewSettings](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/SfCalendar/resourceViewSettings.html).

{% tabs %}
{% highlight dart hl_lines="21" %}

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
  CalendarDataSource? _dataSource;

  @override
  void initState() {
    super.initState();
    _dataSource = _getCalendarDataSource();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: SfCalendar(
          view: CalendarView.timelineWeek,
          dataSource: _dataSource,
          resourceViewSettings: const ResourceViewSettings(size: 120),
        ),
      ),
    );
  }
}

{% endhighlight %}
{% endtabs %}

![Resource panel size](images/resourceview/resource_panel_size.png)

> When `width` is specified along with [size](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/ResourceViewSettings/size.html), `width` takes precedence.

## Scroll to a resource
You can scroll the resource rows vertically to a specific resource using the [scrollToResource](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/scrollToResource.html) method of [CalendarController](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController-class.html). This is useful, for example, to show the resource of an appointment that was just created, without asking the user to scroll the resource list.

Pass the `id` of the [CalendarResource](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarResource-class.html) you want to show. The method returns a `Future<bool>`, which is `true` when the request was handled. Use the optional `alignment` to choose where the row appears in the resource view:

- **ResourceScrollAlignment.start** — The top of the row is placed at the top of the resource view.
- **ResourceScrollAlignment.center** — The row is placed in the middle of the resource view. This is the default.
- **ResourceScrollAlignment.end** — The bottom of the row is placed at the bottom of the resource view.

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
  final CalendarController _calendarController = CalendarController();
  late _AppointmentDataSource _dataSource;

  @override
  void initState() {
    super.initState();
    _dataSource = _getCalendarDataSource();
  }

  Future<void> _showResource(String resourceId) async {
    // Set the date first, then scroll the resource row into view.
    _calendarController.displayDate = DateTime(2020, 08, 25, 14, 0, 0);
    await _calendarController.scrollToResource(
      resourceId,
      alignment: ResourceScrollAlignment.center,
    );
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Resource view'),
          actions: <Widget>[
            IconButton(
              icon: const Icon(Icons.person_search),
              onPressed: () => _showResource('0020'),
            ),
          ],
        ),
        body: SfCalendar(
          view: CalendarView.timelineWeek,
          controller: _calendarController,
          dataSource: _dataSource,
        ),
      ),
    );
  }
}

_AppointmentDataSource _getCalendarDataSource() {
  final List<CalendarResource> resourceColl = <CalendarResource>[];
  for (int i = 1; i <= 30; i++) {
    resourceColl.add(CalendarResource(
      displayName: 'Resource $i',
      id: i.toString().padLeft(4, '0'),
    ));
  }
  return _AppointmentDataSource(<Appointment>[], resourceColl);
}

class _AppointmentDataSource extends CalendarDataSource {
  _AppointmentDataSource(
      List<Appointment> source, List<CalendarResource> resourceColl) {
    appointments = source;
    resources = resourceColl;
  }
}

{% endhighlight %}
{% endtabs %}

>**NOTE**
* Resource rows can be scrolled only in the resource-enabled timeline views: `timelineDay`, `timelineWeek`, `timelineWorkWeek` and `timelineMonth`. The method returns `false` in other views.
* The method only moves the resource rows. To show the date of an appointment, also set the [displayDate](https://pub.dev/documentation/syncfusion_flutter_calendar/latest/calendar/CalendarController/displayDate.html) property, as shown in the example.
* If the row is the first or last one, it is placed at the nearest position the scroll allows.
* Use one `CalendarController` for each `SfCalendar`.

## See also

* [How to add appointment for the selected resources using appointment editor in Flutter event calendar (SfCalendar)?](https://support.syncfusion.com/kb/article/10550/how-to-add-appointment-for-the-selected-resources-using-appointment-editor-in-the-flutter-calendar)
* [How to add resources in the Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10393/how-to-add-resources-in-the-flutter-calendar)
* [How to customize the resource view in the Flutter event calendar (SfCalendar)](https://support.syncfusion.com/kb/article/10738/how-to-customize-the-resource-view-in-the-flutter-calendar)
