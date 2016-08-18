````xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<checklist version="1.0">
    <task name="demo" enablei18n="true">
        This is a demo task.
        <i18n code="zh_CN">
            这是一个示例任务。
        </i18n>
    </task>
</checklist>
````

`task`: Basic `Element`. The attribute `name` is the task name, and the text content is the task description.  
`i18n`: Internationalization support. The attribute `code` shall follow ISO-639. Text content is translation.