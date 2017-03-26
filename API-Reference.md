# API Format

API call is a post request contains a xml to the server.

# API Response

### login

This will return a JSON contains student info.

Example:
```JSON
{
  "UserID":"12345678",
  "Authority":3,
  "IsSeccess":"0",
  "SchoolName":"南方大学"
}
```

### logout

This will return a boolean "true" or "false".

### findUndoExamByStudentID

This will return an array of JSON.

Example:
```JSON
[
  {
    "ExamID":16266,
    "ExamName":"2017年春季-基础物理实验-2 半导体温度计设计与制作",
    "Place":"荔园2栋403",
    "UsePapers":"1058",
    "StartTime":"/Date(1488337620000+0800)/",
    "TimeLength":2343180,
    "EndTime":"/Date(1490680800000+0800)/",
    "TeacherID":"zhangxiangao",
    "TeacherName":"张贤高",
    "Publisher":"霍剑青",
    "PublishTime":"/Date(1488337675037+0800)/",
    "IsCompleted":false,
    "IsOpenExam":false
    }
  ]
```