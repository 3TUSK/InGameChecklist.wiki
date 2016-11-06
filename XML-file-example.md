````xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<checklist version="1.0">
    <task name="demo">
        This is a demo task.
        <i18n locale="zh-CN">
            这是一个示例任务。
        </i18n>
    </task>
</checklist>
````
`checklist`: The main element. Has all `task` element inside.  
`task`: Basic element that represents a single `task`. The attribute `name` is the task name, and the text content is the task description.  
`i18n`: Internationalization support. The attribute `locale` shall follow ISO-639. Text content is translation. This element is optional.