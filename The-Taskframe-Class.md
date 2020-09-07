The library and platform are built around a central class called `Taskframe`. a `Taskframe` is simply a group of annotation tasks with the same parameters, by analogy with Dataframes commonly used in data-science and libraries such as Pandas. The most important parameters of a `Taskframe` are:

* **`data_type`**: the type of data to be annotated: including `image`, `text`, `audio`, `html`, `iframe`, etc.

* **`task_type`**: the type of annotation to perform, including `classification`, `bounding_box`, etc.

