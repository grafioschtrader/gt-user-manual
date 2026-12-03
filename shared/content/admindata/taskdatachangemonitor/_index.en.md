---
title: "Batch processing monitor"
date: 2026-11-30T12:00:00+01:00
draft: false
weight: 40
archetype: "default"
---
{{< app short >}} is a **client-server application**, the back-end is designed for **24/7 operation**. This enables the execution of different **background tasks** in **queues**: most run one after the other, the language model runs beside them and partly at the same time, see [Queues](#queues). Whether the execution of such a background task was successful can be monitored with the **batch processing monitor**. These **background tasks** can be triggered by two specific **events**:
- **Scheduled**: In the configuration file **`application.properties`**, some timed tasks are defined with an execution time as a property.
- **Data changes**: If certain data changes, this can have an impact on other data. {{% product gt %}}For example, if a possible relevant split is detected via the split calendar, one or more additional background tasks are created to process it.{{% /product %}}
  - **Data changes through data sources**: Certain **time-controlled** background tasks change data, which in turn create a new background task.
  - **Data changes by the user**: {{% product gt %}}For example, by the user changing the split or dividend connector on a new or existing instrument.{{% /product %}}

If no background task is executed, the system queries for pending background tasks in a query cycle of 15 seconds.

## Queues
Most background tasks run strictly one after the other in the main queue; at most one task runs there at any time. Tasks that mostly wait on an external service and take long have a queue of their own, so they do not hold up the main queue. {{% product gt %}}Currently these are the language model runs for additional fields ([task 57]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB57" %}})); such a run can take several minutes. As many of them run at the same time as the property `gt.ai.task.parallel` in `application.properties` allows, 3 by default. Two runs for the same additional field never run at the same time.{{% /product %}} Timeout, interruption and the alert about a hanging task work the same in every queue.

{{% product gt %}}
The monitor shows each queue in a tab of its own: **Batch processing monitor** for the main queue, which is selected when the monitor opens, and **Language-model monitor** for the language model runs. Column settings apply per tab, the filter for task types to both. When a background task is created, only the tasks of the queue of the selected tab can be chosen.
{{% /product %}}

## Why this monitor?
Unfortunately, almost no software works flawlessly, and **{{< app short >}}** is no different. The batch processing monitor offers the following advantages:
- Easier monitoring of possible errors in a background task via "**Expanding table row** than via the general **log file** of {{< app short >}}.
- Manual creation of background tasks, so that, for example, a **failed background task** can be performed again.
- Check whether a background task has been created at all and view its **runtime**.

{{% callout info %}} 
It is possible that certain **scheduled background tasks** defined in `application.properties` are executed separately from this **batch monitor** because they do not benefit from the advantages mentioned above. 
{{% /callout %}}

## Properties and table columns
Every user can view the batch processing monitor. **Administrator user rights** are required for **editing**. The individual background tasks are only partially described here, as some of them require extensive knowledge of {{< app short >}}'s architecture. However, there are background tasks that have an effect on both **private** and **split data**. {{% product gt %}}For example, the processing of a split affects the shared data because the corresponding security must be adjusted. However, this also has a direct impact on the private data of the clients who have a position in this security.{{% /product %}}
- **Information object** and ID **entity**: Sometimes certain parameters must be passed to the background task; this is done using the two properties.
- **Priority**: If the time of several tasks of the "**Earliest start time**" property is in the past, the order of execution is based on their **priority**.
- **Status**: This is the status of the process, such as "**Waiting**", "**Running**", "**Executed**", etc.

### Expanding table row
If the indicator for an expanding table row is present. The background task could not be executed without errors. This information can be very helpful for the software developer and possibly also for the administrator.

## Creating or copying and editing background tasks
**Creating** a background task is almost never used. Rather, a failed background task is copied and executed again, possibly after the necessary data has been corrected.

## Deleting background tasks
Administrators can use **Delete all Zombie/cleaned up tasks** in the context menu to remove all tasks with status **Zombie/cleaned up** in one operation. After confirmation, these tasks are deleted from all queues, regardless of the open tab or active filters. Tasks with other statuses, including **Zombie** and **Running**, remain. The table then reloads and the number of deleted tasks is shown.

Background tasks that are not running can be deleted manually. The system also deletes background tasks based on the **End time** property. The retention time in days is defined via `g.task.data.days.preserve` in **Global settings**.

## Interrupting a running background task
A background task may need to be interrupted or canceled. The **administrator** can interrupt a running background task if it supports this{{% product gt %}}; currently these are the tasks with **ID 30, 48, 50, 52 and 57**{{% /product %}}. The context menu offers the interruption only for them, and it affects exactly the chosen task, even when several run in one queue. It is not guaranteed that this will succeed in every case.

{{% callout info %}}
{{< product gt >}}This function was implemented because the daily background task with **ID 30** had not completed itself twice within a year.{{< /product >}} A timeout was also introduced. The system attempts to complete this job, and if this action fails, the task receives the status **zombie**. This thread continues to run but does not block the other tasks that have not yet been executed. Timeout and zombie apply per task, in every queue. When this {{< app short >}} instance is restarted, such tasks receive the **zombie/cleared** status
{{% /callout %}}

## Filter for task types
As the number of different background tasks increases, it can become difficult to focus on specific task categories. A filter dialog can be opened via the menu, allowing a targeted selection of the task types to be displayed. The selected filter settings are saved in the browser and are retained for future visits. If no filter settings are available, all background tasks are displayed.

Unfortunately only in German:
{{< product gt >}}
{{< youtube psAdA4b1bGw >}}
{{< /product >}}

