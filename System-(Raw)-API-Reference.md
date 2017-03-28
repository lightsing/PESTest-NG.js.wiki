# API Format

API call is a post request contains a xml to the server.

# API Request

### updateStudentPaperContent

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

### findStudentInfoByExamIDAndStudentID

This will return an array of JSON.

`PaperContentXml` will be `null` if this exam hasn't been submitted. Otherwise it will be an escaped xml string.

Example:
```JSON
{
  "ExamID":16266,
  "ExamName":"2 半导体温度计设计与制作",
  "StudentID":"1234567",
  "StudentName":"Name",
  "ClassID":12345,
  "ClassName":"2017年春季-基础物理实验-2 半导体温度计设计与制作(2016-03-01 11:07:00)",
  "PaperID":1058,
  "PaperName":"半导体温度计设计",
  "PaperContentXml":'null',
  "GainPoint":0,
  "GainShowPoint":0,
  "IsSubmit":false
}
```

### findPaperContentByPaperID

This will return a escaped XML string.

Using replace to unescape it.

```JavaScript
string.replace(/\\r\\n/g, '\n')   //replace '\\r\\n' to '\n'
      .replace(/\\"/g, '"')       //replace '\\"' to '"'
      .replace(/^\"+|\"+$/g, ''); //trim the '"' of beginning and end
```

For example:
This is a string in JavaScript format.
```
'"<Paper>\\r\\n  <Title>\\r\\n    <PaperID />\\r\\n    <PaperName>半导体温度计设计</PaperName>\\r\\n    <CreaterID>admin</CreaterID>\\r\\n    <Creater>管理员</Creater>\\r\\n    <CreateTime />\\r\\n    <FullScore>100</FullScore>\\r\\n  </Title>\\r\\n  <Content>\\r\\n    <Question Type=\\\"SS\\\">\\r\\n      <QuestionID>1602</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"电桥出现不平衡，在微安计是否有电流流过（  ）。\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <AChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"无 \\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </AChoice>\\r\\n      <BChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"有\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </BChoice>\\r\\n      <CChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"可有可无\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </CChoice>\\r\\n      <DChoice></DChoice>\\r\\n      <EChoice></EChoice>\\r\\n      <FChoice></FChoice>\\r\\n      <GChoice></GChoice>\\r\\n      <StdAnswer>B</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-02-18T10:01:17+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"SS\\\">\\r\\n      <QuestionID>1716</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"当温度增加时，热敏电阻的电阻值就会（  ），电桥出现不平衡，在微安计中就有电流流过。\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <AChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"增大\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </AChoice>\\r\\n      <BChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"减小\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </BChoice>\\r\\n      <CChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"不变\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </CChoice>\\r\\n      <DChoice></DChoice>\\r\\n      <EChoice></EChoice>\\r\\n      <FChoice></FChoice>\\r\\n      <GChoice></GChoice>\\r\\n      <StdAnswer>B</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-02-18T09:52:48+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"MS\\\">\\r\\n      <QuestionID>1603</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"热敏电阻测温实验装置包括：（        ）\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <AChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"直流单臂电桥\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </AChoice>\\r\\n      <BChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"检流计\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </BChoice>\\r\\n      <CChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"待测热敏电阻和温度计\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </CChoice>\\r\\n      <DChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"调压器\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </DChoice>\\r\\n      <EChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"电压表\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </EChoice>\\r\\n      <FChoice>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"电阻箱\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </FChoice>\\r\\n      <GChoice></GChoice>\\r\\n      <StdAnswer>ABCDF</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-05-04T22:05:08.77+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"BL\\\">\\r\\n      <QuestionID>2010</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"在半导体温度计设计实验中,为了用微安表盘刻度读出对应的温度值,应根据【1】 电阻---温度特性曲线,借助【2】,读出测温范围内,每隔一定阻值的【3】值,并将【4】表盘刻度改成温度刻度.\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"A: 电阻箱   B:热敏电阻  C:电流  D:温度\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <StdAnswer>B;A;C;C</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-05-04T23:45:29.47+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"TF\\\">\\r\\n      <QuestionID>1713</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"微安计中的电流的大小直接反映了热敏电阻的阻值的大小，因此就可以利用这种“非平衡电桥”的电路原理来实现对温度的测量。\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <StdAnswer>正确</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-02-18T09:49:18+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"TF\\\">\\r\\n      <QuestionID>1712</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"半导体温度计可以用来测量任意的高温。\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <StdAnswer>错误</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-02-18T09:48:51+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"TF\\\">\\r\\n      <QuestionID>1711</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"设计半导体温度计时，要注意利用热敏电阻的伏安特性曲线确定最大工作电流。\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <StdAnswer>正确</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-02-18T09:48:16+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"TF\\\">\\r\\n      <QuestionID>1709</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"最大工作电流对应热敏电阻伏安特性曲线拐点处的电流值.这是因为,当电流小时在热敏电阻上的功耗不足以改变热敏电阻的温度,因而符合欧姆定律,此时热敏电阻的阻值主要与外界温度有关,电流的影响可忽略不计。 \\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <StdAnswer>正确</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-05-04T22:08:01.233+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"TF\\\">\\r\\n      <QuestionID>1714</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"虽然热敏电阻对温度非常灵敏，但通常每个元件可适用的范围都不太宽，所以应根据所要测量温度的上、下限,即测温范围,选用具有合适阻值的电阻和具有合适材料常数B值的热敏电阻以及相应的测温电路。\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <StdAnswer>正确</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-05-04T22:06:14.49+08:00</CreateTime>\\r\\n    </Question>\\r\\n    <Question Type=\\\"TF\\\">\\r\\n      <QuestionID>1715</QuestionID>\\r\\n      <Describe>\\r\\n        <DOC>\\r\\n          <Paragraph Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\">\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"为了保证电桥两端所需的电压，通常在电源电路中串联一个可变电阻器 \\\" TextDecorations=\\\"\\\" />\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Italic\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"R\\\" TextDecorations=\\\"\\\" />\\r\\n            <Inline Type=\\\"Run\\\" Name=\\\"\\\" FontFamily=\\\"Arial,Simsun\\\" FontSize=\\\"13\\\" FontStretch=\\\"Normal\\\" FontStyle=\\\"Normal\\\" FontWeight=\\\"Normal\\\" Foreground=\\\"#FF000000\\\" Text=\\\"，它的电阻值应根据电桥电路中的总电流来选择。\\\" TextDecorations=\\\"\\\" />\\r\\n          </Paragraph>\\r\\n          <ImageCollection></ImageCollection>\\r\\n        </DOC>\\r\\n      </Describe>\\r\\n      <LabID>154</LabID>\\r\\n      <StdAnswer>正确</StdAnswer>\\r\\n      <TotalScore>10</TotalScore>\\r\\n      <StudentAnswer />\\r\\n      <StudentScore />\\r\\n      <CreaterID>admin</CreaterID>\\r\\n      <Creater>管理员</Creater>\\r\\n      <CreateTime>2013-05-04T22:05:51.78+08:00</CreateTime>\\r\\n    </Question>\\r\\n  </Content>\\r\\n</Paper>"'
```

### findStudentInfoByExamIDAndStudentID

The response is a JSON.

Example:
```JavaScript
{
  "ExamID":16266,
  "ExamName":"2 半导体温度计设计与制作",
  "StudentID":"12345678",
  "StudentName":"Student",
  "ClassID":12345,
  "ClassName":"2017年春季-基础物理实验-2 半导体温度计设计与制作(2017-03-01 11:07:00)",
  "PaperID":1058,
  "PaperName":"半导体温度计设计",
  "PaperContentXml":null,
  "GainPoint":0,
  "GainShowPoint":0,
  "IsSubmit":false
}
```

### Lab Dowload

Actually this isn't an API.

Lab content can be download at `http://url/FileUpload/LabConfig/<name>.zip` and `http://url/FileUpload/labConfig/<name>.lab`.

The second file is just a xml.