## API Reference

### constructor(info)

info is a JS object.

```JavaScript
{
  userID: '12345678'
}
```

If `password` is `undefined`, users' password will be initialized as `userID`

```JavaScript
{
  userID: '12345678',
  password: '12345678'
}
```

### login()

`login()` won't return any value. If error occurs, an exception will be thrown.

Possible exceptions:
* `Invaild username or password.`
* `Error occured when processing the response.`
* Other unhandled exception.

### logout()

As long as `logout` is not important (doesn't have any meaning) in this system, this API won't give any response even error occurs.

You can just call it if you want, without expecting anything will happen.

### getUnfinishedExamInfo()

This is a wrapper for the system API `findUndoExamByStudentID`, which will return an array of JSON.
In the JSON, the date part is parsed to a `Date` object. And other value is JavaScript native value.

Exmaple:

```
[ { ExamID: 16266,
    ExamName: '2017年春季-基础物理实验-2 半导体温度计设计与制作',
    Place: '荔园2栋403',
    UsePapers: '1058',
    StartTime: 2017-03-01T03:07:00.800Z,
    TimeLength: 2343180,
    EndTime: 2017-03-28T06:00:00.800Z,
    TeacherID: 'zhangxiangao',
    TeacherName: '张贤高',
    Publisher: '霍剑青',
    PublishTime: 2017-03-01T03:07:55.837Z,
    IsCompleted: false,
    IsOpenExam: false } ]
```
