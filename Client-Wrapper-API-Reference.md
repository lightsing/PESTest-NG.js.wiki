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

<del>As long as `logout` is not important (doesn't have any meaning) in this system,</del> this API won't give any response even error occurs.

p.s: I'm sorry that I found this API is real for `logout` purpose. The official system use the API `isOnline`, if the user is online, the system won't allow user to login. However, you can still use all of the APIs. <del>(Is the brain of the official developer full of shits?)</del>

So, I highly recommend you keep the option `loginUse` of `isOnline` `false`. And call `logout` method immediately after you call `login`.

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

### getPaper(paperID)

You need the `paperID` first, which is available in `getUnfinishedExamInfo()` or the raw API `getExamInfo(examID, userID)`.


This API will return an instance of class `Paper`. Look at the src to get more info about this class before I write doc for classes.

### finishExam(info)

`info` is the element of `getUnfinishedExamInfo()` result array.

This function will try to complete all questions and submit it. 

But trust me, the experiment question cannot get the right answer for now, however you can still get a full score. <del>Because this fucking damn system didn't do the integrity check. So, if you realize something, pls do not speak out.</del> 