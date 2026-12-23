---
title: Zotero加交叉引用的宏
slug: zotero-plus-crossreference-macros-27tbns
url: /post/zotero-plus-crossreference-macros-27tbns.html
date: '2026-12-23T22:16:07+08:00'
lastmod: '2026-12-23T22:28:46+08:00'
tags:
  - Zotero
  - Office
keywords: Zotero,Office
toc: true
isCJKLanguage: true
---



# Zotero加交叉引用的宏

‍

在  [altairwei/ZoteroLinkCitation: An MS Word macro that links author-date or number style citations of Zotero to their bibliography entry.](https://github.com/altairwei/ZoteroLinkCitation)

的基础上稍微修改，可以更多兼容不同的样式，但是不保完全正确。

如果使用原宏代码支持的样式，最好还是使用原代码。

![image](/images/image-20261223222305-6h5ze2v.png)

```vbscript
' An MS Word macro that links author-date or number style citations to their bibliography entry.
' altair_wei@outlook.com
' https://github.com/altairwei/ZoteroLinkCitation
' Windows adaptation using visible numeric or author-date formatting.

Option Explicit

Type Citation
    BibPattern As String
    Start As Long
    End As Long
End Type

'-------------------------------------------------------------------
' VBA JSON Parser
' https://medium.com/swlh/excel-vba-parse-json-easily-c2213f4d8e7a
'-------------------------------------------------------------------

Private p&, token, dic

Private Sub DictSet(ByVal dictObj As Object, ByVal key As Variant, ByVal value As Variant)
    If Not dictObj.Exists(key) Then
        dictObj.Add key, value
    End If
End Sub

Private Function ParseJSON(json$, Optional key$ = "obj") As Object
    p = 1
    token = Tokenize(json)
    Set dic = CreateDict()
    If token(p) = "{" Then ParseObj key Else ParseArr key
    Set ParseJSON = dic
End Function

Private Function ParseObj(key$)
    Do: p = p + 1
        Select Case token(p)
            Case "]"
            Case "[":  ParseArr key
            Case "{"
                       If token(p + 1) = "}" Then
                           p = p + 1
                           DictSet dic, key, "null"
                       Else
                           ParseObj key
                       End If
                
            Case "}":  key = ReducePath(key): Exit Do
            Case ":":  key = key & "." & token(p - 1)
            Case ",":  key = ReducePath(key)
            Case Else: If token(p + 1) <> ":" Then DictSet dic, key, token(p)
        End Select
    Loop
End Function

Private Function ParseArr(key$)
    Dim e&
    Do: p = p + 1
        Select Case token(p)
            Case "}"
            Case "{":  ParseObj key & ArrayID(e)
            Case "[":  ParseArr key & ArrayID(e)
            Case "]":  Exit Do
            Case ":":  key = key & ArrayID(e)
            Case ",":  e = e + 1
            Case Else: DictSet dic, key & ArrayID(e), token(p)
        End Select
    Loop
End Function

Private Function Tokenize(s$)
    #If Mac Then
        Tokenize = TokenizeVBA(s)
    #Else
        Const Pattern = """(([^""\\]|\\.)*)""|[+\-]?(?:0|[1-9]\d*)(?:\.\d*)?(?:[eE][+\-]?\d+)?|\w+|[^\s""']+?"
        Tokenize = RExtract(s, Pattern, True)
    #End If
End Function

Private Function RExtract(s$, Pattern, Optional bGroup1Bias As Boolean, Optional bGlobal As Boolean = True)
  Dim c&, m, n
  Dim v()
  With CreateObject("VBScript.RegExp")
    .Global = bGlobal
    .MultiLine = False
    .IgnoreCase = True
    .Pattern = Pattern
    If .TEST(s) Then
      Set m = .Execute(s)
      ReDim v(1 To m.Count)
      For Each n In m
        c = c + 1
        v(c) = n.value
        If bGroup1Bias Then If Len(n.submatches(0)) Or n.value = """""" Then v(c) = n.submatches(0)
      Next
    End If
  End With
  RExtract = v
End Function

' Pure VBA JSON tokenizer for macOS compatibility (no VBScript.RegExp dependency)
Private Function TokenizeVBA(s$)
    Dim tokens() As String
    Dim tCount As Long
    Dim i As Long
    Dim sLen As Long
    Dim ch As String
    Dim strVal As String
    Dim numStr As String
    Dim word As String

    sLen = Len(s)
    tCount = 0
    ReDim tokens(1 To sLen + 1)

    i = 1
    Do While i <= sLen
        ch = Mid(s, i, 1)

        ' Skip whitespace
        If ch = " " Or ch = vbCr Or ch = vbLf Or ch = vbTab Then
            i = i + 1

        ' String literal
        ElseIf ch = """" Then
            strVal = ""
            i = i + 1
            Do While i <= sLen
                ch = Mid(s, i, 1)
                If ch = "\" Then
                    ' Keep escape sequences as-is (matching regex behavior)
                    strVal = strVal & ch
                    i = i + 1
                    If i <= sLen Then
                        strVal = strVal & Mid(s, i, 1)
                    End If
                ElseIf ch = """" Then
                    Exit Do
                Else
                    strVal = strVal & ch
                End If
                i = i + 1
            Loop
            i = i + 1
            tCount = tCount + 1
            tokens(tCount) = strVal

        ' Number (optionally with sign)
        ElseIf ch Like "[0-9]" Or _
               (ch = "-" And i + 1 <= sLen And Mid(s, i + 1, 1) Like "[0-9]") Or _
               (ch = "+" And i + 1 <= sLen And Mid(s, i + 1, 1) Like "[0-9]") Then
            numStr = ch
            i = i + 1
            Do While i <= sLen
                ch = Mid(s, i, 1)
                If ch Like "[0-9]" Or ch = "." Then
                    numStr = numStr & ch
                    i = i + 1
                ElseIf ch = "e" Or ch = "E" Then
                    numStr = numStr & ch
                    i = i + 1
                    ' Optional sign after exponent
                    If i <= sLen Then
                        ch = Mid(s, i, 1)
                        If ch = "+" Or ch = "-" Then
                            numStr = numStr & ch
                            i = i + 1
                        End If
                    End If
                Else
                    Exit Do
                End If
            Loop
            tCount = tCount + 1
            tokens(tCount) = numStr

        ' Word (true, false, null, identifiers)
        ElseIf ch Like "[A-Za-z_]" Then
            word = ch
            i = i + 1
            Do While i <= sLen
                ch = Mid(s, i, 1)
                If ch Like "[A-Za-z0-9_]" Then
                    word = word & ch
                    i = i + 1
                Else
                    Exit Do
                End If
            Loop
            tCount = tCount + 1
            tokens(tCount) = word

        ' Punctuation and other single characters
        Else
            tCount = tCount + 1
            tokens(tCount) = ch
            i = i + 1
        End If
    Loop

    If tCount > 0 Then
        ReDim Preserve tokens(1 To tCount)
    Else
        ReDim tokens(1 To 1)
        tokens(1) = ""
    End If

    TokenizeVBA = tokens
End Function

Private Function ArrayID$(e)
    ArrayID = "(" & e & ")"
End Function

Private Function ReducePath$(key$)
    If InStr(key, ".") Then ReducePath = Left(key, InStrRev(key, ".") - 1) Else ReducePath = key
End Function

Private Function CreateDict() As Object
    #If Mac Then
        Set CreateDict = New CustomDictionary
    #Else
        Set CreateDict = CreateObject("Scripting.Dictionary")
    #End If
End Function

Function GetFilteredValues(dic, match)
    Dim c&, i&, v, w
    v = dic.keys
    ReDim w(1 To dic.Count)
    For i = 0 To UBound(v)
        If v(i) Like match Then
            c = c + 1
            w(c) = dic.Item(v(i))
        End If
    Next
    ReDim Preserve w(1 To c)
    GetFilteredValues = w
End Function

Function GetFilteredTable(dic, cols)
    Dim c&, i&, j&, v, w, z
    v = dic.keys
    z = GetFilteredValues(dic, cols(0))
    ReDim w(1 To UBound(z), 1 To UBound(cols) + 1)
    For j = 1 To UBound(cols) + 1
         z = GetFilteredValues(dic, cols(j - 1))
         For i = 1 To UBound(z)
            w(i, j) = z(i)
         Next
    Next
    GetFilteredTable = w
End Function

'-------------------------------------------------------------------
' ZoteroLinkCitation Utilities
'-------------------------------------------------------------------

Private Sub QuickSort(arr As Variant, inLow As Long, inHigh As Long)
    Dim pivot As String
    Dim tmpSwap As Variant
    Dim low As Long
    Dim high As Long
    
    low = inLow
    high = inHigh
    pivot = arr((low + high) \ 2)
    
    While (low <= high)
        While (arr(low) < pivot And low < inHigh)
            low = low + 1
        Wend
        
        While (pivot < arr(high) And high > inLow)
            high = high - 1
        Wend
        
        If (low <= high) Then
            tmpSwap = arr(low)
            arr(low) = arr(high)
            arr(high) = tmpSwap
            low = low + 1
            high = high - 1
        End If
    Wend
    
    If (inLow < high) Then QuickSort arr, inLow, high
    If (low < inHigh) Then QuickSort arr, low, inHigh
End Sub

Private Function ExtractZoteroPrefData() As String
    Dim prop As Variant
    Dim dict As Object
    Set dict = CreateDict()

    For Each prop In ActiveDocument.CustomDocumentProperties
        If Left(prop.Name, 11) = "ZOTERO_PREF" Then
            dict.Item(prop.Name) = prop.Value
        End If
    Next prop
    
    Dim sortedKeys As Variant
    sortedKeys = dict.Keys
    Call QuickSort(sortedKeys, LBound(sortedKeys), UBound(sortedKeys))

    Dim concatenatedValues As String
    Dim key As Variant
    For Each key In sortedKeys
        concatenatedValues = concatenatedValues & dict.Item(key)
    Next key

    ExtractZoteroPrefData = concatenatedValues
End Function

' Extract an attribute value from the first matching XML tag (for macOS compatibility)
Private Function GetXmlTagAttribute(ByVal xml As String, ByVal tagName As String, ByVal attrName As String) As String
    Dim pos As Long
    pos = InStr(1, xml, "<" & tagName, vbTextCompare)
    If pos = 0 Then
        GetXmlTagAttribute = ""
        Exit Function
    End If

    Dim tagEnd As Long
    tagEnd = InStr(pos, xml, ">")
    If tagEnd = 0 Then
        GetXmlTagAttribute = ""
        Exit Function
    End If

    Dim tagContent As String
    tagContent = Mid(xml, pos, tagEnd - pos + 1)

    Dim attrPos As Long
    attrPos = InStr(1, tagContent, attrName & "=""", vbTextCompare)
    If attrPos = 0 Then
        GetXmlTagAttribute = ""
        Exit Function
    End If

    Dim valueStart As Long
    valueStart = attrPos + Len(attrName) + 2
    Dim valueEnd As Long
    valueEnd = InStr(valueStart, tagContent, """")
    If valueEnd = 0 Then
        GetXmlTagAttribute = ""
        Exit Function
    End If

    GetXmlTagAttribute = Mid(tagContent, valueStart, valueEnd - valueStart)
End Function

' Find a <pref> tag with a specific name attribute and return its value attribute (for macOS compatibility)
Private Function GetXmlPrefValue(ByVal xml As String, ByVal prefName As String) As String
    Dim searchPattern As String
    searchPattern = "name=""" & prefName & """"

    Dim pos As Long
    pos = 1
    Do
        pos = InStr(pos, xml, "<pref", vbTextCompare)
        If pos = 0 Then
            GetXmlPrefValue = ""
            Exit Function
        End If

        Dim tagEnd As Long
        tagEnd = InStr(pos, xml, ">")
        If tagEnd = 0 Then
            GetXmlPrefValue = ""
            Exit Function
        End If

        Dim tagContent As String
        tagContent = Mid(xml, pos, tagEnd - pos + 1)

        If InStr(1, tagContent, searchPattern, vbTextCompare) > 0 Then
            Dim attrPos As Long
            attrPos = InStr(1, tagContent, "value=""", vbTextCompare)
            If attrPos = 0 Then
                GetXmlPrefValue = ""
                Exit Function
            End If

            Dim valueStart As Long
            valueStart = attrPos + 7
            Dim valueEnd As Long
            valueEnd = InStr(valueStart, tagContent, """")
            If valueEnd = 0 Then
                GetXmlPrefValue = ""
                Exit Function
            End If

            GetXmlPrefValue = Mid(tagContent, valueStart, valueEnd - valueStart)
            Exit Function
        End If

        pos = tagEnd + 1
    Loop
End Function

Private Function GetZoteroPrefsFromXml(zoteroData As String) As Object
    Dim dict As Object
    Set dict = CreateDict()

    #If Mac Then
        dict.Item("data-version") = GetXmlTagAttribute(zoteroData, "data", "data-version")
        dict.Item("zotero-version") = GetXmlTagAttribute(zoteroData, "data", "zotero-version")
        dict.Item("session-id") = GetXmlTagAttribute(zoteroData, "session", "id")

        Dim styleIdFull As String
        styleIdFull = GetXmlTagAttribute(zoteroData, "style", "id")
        If Len(styleIdFull) > 0 Then
            Dim segments() As String
            segments = Split(styleIdFull, "/")
            dict.Item("style-id") = segments(UBound(segments))
            dict.Item("hasBibliography") = GetXmlTagAttribute(zoteroData, "style", "hasBibliography")
            dict.Item("bibliographyStyleHasBeenSet") = GetXmlTagAttribute(zoteroData, "style", "bibliographyStyleHasBeenSet")
        End If

        dict.Item("pref-fieldType") = GetXmlPrefValue(zoteroData, "fieldType")
    #Else
        Dim xmlDoc As Object
        Set xmlDoc = CreateObject("MSXML2.DOMDocument.6.0")

        xmlDoc.Async = False
        xmlDoc.LoadXML zoteroData

        If xmlDoc.ParseError.ErrorCode <> 0 Then
            MsgBox "XML Parse Error: " & xmlDoc.ParseError.Reason
            Set GetZoteroPrefsFromXml = dict
            Exit Function
        End If

        Dim dataElem As Object
        Set dataElem = xmlDoc.SelectSingleNode("//data")
        If Not dataElem Is Nothing Then
            dict.Item("data-version") = dataElem.getAttribute("data-version")
            dict.Item("zotero-version") = dataElem.getAttribute("zotero-version")
        End If

        Dim sessionElem As Object
        Set sessionElem = xmlDoc.SelectSingleNode("//session")
        If Not sessionElem Is Nothing Then
            dict.Item("session-id") = sessionElem.getAttribute("id")
        End If

        Dim styleElem As Object
        Set styleElem = xmlDoc.SelectSingleNode("//style")
        If Not styleElem Is Nothing Then
            Dim segments() As String
            segments = Split(styleElem.getAttribute("id"), "/")
            dict.Item("style-id") = segments(UBound(segments))
            dict.Item("hasBibliography") = styleElem.getAttribute("hasBibliography")
            dict.Item("bibliographyStyleHasBeenSet") = styleElem.getAttribute("bibliographyStyleHasBeenSet")
        End If

        Dim prefElem As Object
        Set prefElem = xmlDoc.SelectSingleNode("//prefs/pref[@name='fieldType']")
        If Not prefElem Is Nothing Then
            dict.Item("pref-fieldType") = prefElem.getAttribute("value")
        End If
    #End If

    Set GetZoteroPrefsFromXml = dict
End Function

Private Function GetZoteroPrefsFromJson(zoteroData As String) As Object
    Dim jsonObj As Object
    Set jsonObj = ParseJSON(Trim(zoteroData), "prefs")

    Dim dict As Object
    Set dict = CreateDict()

    dict.Item("data-version") = jsonObj.Item("prefs.dataVersion")
    dict.Item("zotero-version") = jsonObj.Item("prefs.zoteroVersion")
    dict.Item("session-id") = jsonObj.Item("prefs.sessionID")

    Dim segments() As String
    segments = Split(jsonObj.Item("prefs.style.styleID"), "/")
    dict.Item("style-id") = segments(UBound(segments))
    dict.Item("hasBibliography") = jsonObj.Item("prefs.style.hasBibliography")
    dict.Item("bibliographyStyleHasBeenSet") = jsonObj.Item("prefs.style.bibliographyStyleHasBeenSet")

    dict.Item("pref-fieldType") = jsonObj.Item("prefs.prefs.fieldType")

    Set GetZoteroPrefsFromJson = dict
End Function

Private Function GetZoteroPrefs() As Object
    Dim zoteroData As String
    zoteroData = ExtractZoteroPrefData()

    Dim firstChar As String
    firstChar = Left(Trim(zoteroData), 1)

    Select Case firstChar
        Case "<"
            Set GetZoteroPrefs = GetZoteroPrefsFromXml(zoteroData)
        Case "{", "["
            Set GetZoteroPrefs = GetZoteroPrefsFromJson(zoteroData)
        Case Else
            Err.Raise vbObjectError + 1, "GetZoteroPrefs", "Can not find Zotero Preference in this document."
    End Select

End Function

Private Function RemoveSpecifiedHtmlTags(inputString As String, tagsToRemove As Variant) As String
    Dim tag As Variant

    #If Mac Then
        Dim pos As Long, endPos As Long
        For Each tag In tagsToRemove
            ' Remove closing tags: </tag>
            inputString = Replace(inputString, "</" & tag & ">", "", Compare:=vbTextCompare)
            ' Remove simple opening tags: <tag>
            inputString = Replace(inputString, "<" & tag & ">", "", Compare:=vbTextCompare)
            ' Remove opening tags with attributes: <tag ...>
            Do
                pos = InStr(1, inputString, "<" & tag & " ", vbTextCompare)
                If pos = 0 Then Exit Do
                endPos = InStr(pos, inputString, ">")
                If endPos = 0 Then Exit Do
                inputString = Left(inputString, pos - 1) & Mid(inputString, endPos + 1)
            Loop
        Next tag
    #Else
        Dim regex As Object
        Set regex = CreateObject("VBScript.RegExp")

        For Each tag In tagsToRemove
            With regex
                .Global = True
                .IgnoreCase = True
                .Pattern = "</?" & tag & ".*?>"
                inputString = .Replace(inputString, "")
            End With
        Next tag
    #End If

    RemoveSpecifiedHtmlTags = inputString
End Function

Private Function RemoveHtmlTags(inputString As String) As String
    Dim tagsToRemove() As Variant
    tagsToRemove = Array("i", "sub", "sup")

    RemoveHtmlTags = RemoveSpecifiedHtmlTags(inputString, tagsToRemove)
End Function

Function SimpleHash(ByVal inputString As String) As String
    Dim i As Long
    Dim hashValue As Long

    For i = 1 To Len(inputString)
        hashValue = hashValue + (Asc(Mid(inputString, i, 1)) * i)
    Next i

    Dim modValue As Long
    modValue = 100
    hashValue = hashValue Mod modValue

    If hashValue < 0 Then
        hashValue = hashValue + modValue
    End If

    SimpleHash = Format$(hashValue, "000")
End Function

Private Function ConvertToBookmarkName(ByVal str As String) As String
    Dim result As String
    Dim i As Integer

    ' Replace illegal characters
    result = Replace(str, " ", "_")
    For i = 1 To Len(result)
        ' Check each character and replace if not alphanumeric or underscore
        If Not (Mid(result, i, 1) Like "[A-Za-z0-9_]") Then
            Mid(result, i, 1) = "_"
        End If
    Next i

    ' Avoid starting with a digit
    If Left(result, 1) Like "[0-9]" Then
        result = "_" & result
    End If

    ' Limit the length to 40 characters
    If Len(result) > 40 Then
        result = Left(result, 36)
        result = result & "_" & SimpleHash(str)
    End If

    ConvertToBookmarkName = result
End Function

Private Sub AssertArrayLengthsEqual(array1 As Variant, array2 As Variant)
    If Not UBound(array1) - LBound(array1) = UBound(array2) - LBound(array2) Then
        MsgBox "Assertion Failed: The lengths of the two arrays are not equal.", vbCritical, "Assertion Failed"
        Err.Raise Number:=vbObjectError + 513, Description:="Array length assertion failed."
    End If
End Sub

Private Function ParseCSLCitationJson(ByVal code As String) As Object
    Dim jsonObj As Object
    Set jsonObj = ParseJSON(Trim(Replace(code, "ADDIN ZOTERO_ITEM CSL_CITATION", "")), "CSL")
    Set ParseCSLCitationJson = jsonObj
End Function

Function StyleExists(ByVal styleToTest As String, ByVal docToTest as Word.Document) As Boolean
    Dim testStyle as Word.Style
    On Error Resume Next
    Set testStyle = docToTest.Styles(styleToTest)
    StyleExists = Not testStyle Is Nothing
End Function

'-------------------------------------------------------------------
' Citation Style Handler
'-------------------------------------------------------------------

' Such as (Dweba et al., 2017; Hu et al., 2022; Moonjely et al., 2023)
'-------------------------------------------------------------------
'-------------------------------------------------------------------
' GB/T 7714 support
'-------------------------------------------------------------------

Private Function GbTMatches(ByVal value As String, ByVal pattern As String) As Object
    Dim regex As Object
    Set regex = CreateObject("VBScript.RegExp")
    regex.Global = True
    regex.IgnoreCase = True
    regex.Pattern = pattern
    Set GbTMatches = regex.Execute(value)
End Function

Private Function GbTNormalize(ByVal value As String) As String
    ' All replacements preserve offsets in the original field result.
    value = Replace(value, ChrW(65288), "(")
    value = Replace(value, ChrW(65289), ")")
    value = Replace(value, ChrW(65339), "[")
    value = Replace(value, ChrW(65341), "]")
    value = Replace(value, ChrW(65292), ",")
    value = Replace(value, ChrW(65307), ";")
    value = Replace(value, ChrW(8211), "-")
    value = Replace(value, ChrW(8212), "-")
    value = Replace(value, ChrW(8722), "-")
    value = Replace(value, ChrW(160), " ")
    value = Replace(value, ChrW(8239), " ")
    value = Replace(value, ChrW(12289), ",")
    value = Replace(value, ChrW(8208), "-")
    value = Replace(value, ChrW(8209), "-")
    value = Replace(value, ChrW(65293), "-")

    Dim digit As Long, raisedDigits As Variant
    raisedDigits = Array(8304, 185, 178, 179, 8308, 8309, 8310, 8311, 8312, 8313)
    For digit = 0 To 9
        value = Replace(value, ChrW(65296 + digit), CStr(digit))
        value = Replace(value, ChrW(raisedDigits(digit)), CStr(digit))
    Next digit
    GbTNormalize = value
End Function

Private Sub GbTLoadBibliography(ByVal bibliography As Field, _
    ByVal entries As Collection, ByVal numberEntries As Object)

    Dim paragraph As Paragraph, entry As Range, result As Range
    Dim text As String, label As Object, number As String, anchor As String

    Set result = bibliography.Result
    For Each paragraph In result.Paragraphs
        Set entry = paragraph.Range
        entry.SetRange Start:=MaximumPosition(entry.Start, result.Start), _
            End:=MinimumPosition(entry.End, result.End)

        text = Trim$(entry.Text)
        If Len(Replace(text, vbCr, "")) > 0 Then
            anchor = "ZoteroGBT_Entry_" & (entries.Count + 1)
            entry.Collapse wdCollapseStart
            entry.Document.Bookmarks.Add Name:=anchor, Range:=entry
            entries.Add Array(anchor, text)

            Set label = GbTMatches(GbTNormalize(text), _
                "^\s*(
$$
([0-9]+)
$$
|$([0-9]+)$|([0-9]+)([.)]\s|[ \t]*\t))")
            number = ""
            If label.Count > 0 Then
                number = label(0).SubMatches(1) & label(0).SubMatches(2) & label(0).SubMatches(3)
            ElseIf paragraph.Range.ListFormat.ListType = wdListSimpleNumbering Then
                Set label = GbTMatches(paragraph.Range.ListFormat.ListString, _
                    "^\s*[
$$
(]?([0-9]+)[.)
$$
]?\s*$")
                If label.Count > 0 Then number = label(0).SubMatches(0)
            End If

            If Len(number) > 0 Then
                If numberEntries.Exists(number) Then
                    numberEntries.Item(number) = ""
                Else
                    numberEntries.Add number, anchor
                End If
            End If
        End If
    Next paragraph
End Sub

Private Function MaximumPosition(ByVal leftValue As Long, ByVal rightValue As Long) As Long
    MaximumPosition = leftValue
    If rightValue > leftValue Then MaximumPosition = rightValue
End Function

Private Function MinimumPosition(ByVal leftValue As Long, ByVal rightValue As Long) As Long
    MinimumPosition = leftValue
    If rightValue < leftValue Then MinimumPosition = rightValue
End Function

Private Sub GbTPlanNumbers(ByVal text As String, ByVal numberEntries As Object, _
    ByVal links As Collection)

    Const listPattern As String = "[ \t]*[0-9]+([ \t]*[,;-][ \t]*[0-9]+)*[ \t]*"
    Dim groups As Object, group As Object, number As Object, anchor As String

    Set groups = GbTMatches(text, "
$$
" & listPattern & "
$$
|$" & listPattern & "$")
    If groups.Count = 0 Then Set groups = GbTMatches(text, "^" & listPattern & "$")

    For Each group In groups
        For Each number In GbTMatches(group.Value, "[0-9]+")
            If numberEntries.Exists(number.Value) Then
                anchor = numberEntries.Item(number.Value)
                If Len(anchor) > 0 Then
                    links.Add Array(group.FirstIndex + number.FirstIndex, number.Length, anchor)
                End If
            End If
        Next number
    Next group
End Sub

Private Function GbTJsonValue(ByVal json As Object, ByVal key As String) As String
    If json.Exists(key) Then GbTJsonValue = CStr(json.Item(key))
End Function

Private Function GbTAuthorName(ByVal json As Object, ByVal itemKey As String) As String
    Dim role As Variant, nameKey As String

    For Each role In Array("author", "composer", "illustrator", "director", "editor")
        nameKey = itemKey & CStr(role) & "(0)."
        GbTAuthorName = GbTJsonValue(json, nameKey & "family")
        If Len(GbTAuthorName) = 0 Then GbTAuthorName = GbTJsonValue(json, nameKey & "literal")
        If Len(GbTAuthorName) > 0 Then Exit Function
    Next role
End Function

Private Function GbTMatchAuthor(ByVal authorText As String, ByVal authorName As String) As Boolean
    If Len(authorName) = 0 Then Exit Function

    Dim position As Long, nextPosition As Long
    position = InStr(1, authorText, authorName, vbTextCompare)
    If position = 0 Then Exit Function

    ' A surname such as Li must not match Liu.
    If authorName Like "*[A-Za-z]" Then
        nextPosition = position + Len(authorName)
        If Mid$(authorText, nextPosition, 1) Like "[A-Za-z]" Then Exit Function
    End If
    If authorName Like "[A-Za-z]*" And position > 1 Then
        If Mid$(authorText, position - 1, 1) Like "[A-Za-z]" Then Exit Function
    End If
    GbTMatchAuthor = True
End Function

Private Function GbTTitleEntry(ByVal title As String, ByVal entries As Collection, _
    ByVal titleCache As Object) As Variant

    Dim entry As Variant, target As Variant, titleStart As Long
    If Not titleCache.Exists(title) Then
        target = Array("", "")
        For Each entry In entries
            titleStart = InStr(1, entry(1), title, vbTextCompare)
            If titleStart > 0 Then
                If Len(target(0)) > 0 Then
                    target = Array("", "")
                    Exit For
                End If
                target = Array(entry(0), Left$(entry(1), titleStart - 1))
            End If
        Next entry
        titleCache.Add title, target
    End If
    GbTTitleEntry = titleCache.Item(title)
End Function

Private Sub GbTPlanAuthorYears(ByVal citationField As Field, ByVal text As String, _
    ByVal entries As Collection, ByVal titleCache As Object, ByVal links As Collection)

    Dim json As Object, itemIndex As Long, itemKey As String
    Dim title As String, authorName As String, year As String
    Dim items As New Collection, item As Variant, target As Variant

    Set json = ParseCSLCitationJson(citationField.Code)
    Do While json.Exists("CSL.citationItems(" & itemIndex & ").id") Or _
             json.Exists("CSL.citationItems(" & itemIndex & ").itemData.title")
        itemKey = "CSL.citationItems(" & itemIndex & ").itemData."
        title = RemoveHtmlTags(GbTJsonValue(json, itemKey & "title"))
        year = GbTJsonValue(json, itemKey & "issued.date-parts(0)(0)")
        If Len(year) = 0 Then year = GbTJsonValue(json, itemKey & "accessed.date-parts(0)(0)")

        If Len(title) > 0 And Len(year) > 0 Then
            target = GbTTitleEntry(title, entries, titleCache)
            authorName = GbTAuthorName(json, itemKey)
            items.Add Array(year, authorName, target(0), target(1))
        End If
        itemIndex = itemIndex + 1
    Loop

    Dim group As Object, match As Object, years As Object, separator As Object
    Dim authorText As String, betweenYears As String
    Dim anchor As String, suffixedAnchor As String
    Dim count As Long, suffixedCount As Long, previousYearEnd As Long

    For Each group In GbTMatches(text, "[^();]+")
        Set years = GbTMatches(group.Value, "\b([12][0-9]{3})([a-z]?)\b")
        authorText = ""
        previousYearEnd = 0

        For Each match In years
            betweenYears = Mid$(group.Value, previousYearEnd + 1, _
                match.FirstIndex - previousYearEnd)
            If previousYearEnd = 0 Then
                authorText = Trim$(Replace(Replace(betweenYears, ",", " "), "[", " "))
            Else
                ' A comma may introduce another author or another year of the same author.
                Set separator = GbTMatches(betweenYears, "^[ \t\]]*,[ \t]*")
                If separator.Count = 0 Then Exit For
                betweenYears = Trim$(Mid$(betweenYears, separator(0).Length + 1))
                betweenYears = Trim$(Replace(Replace(betweenYears, ",", " "), "[", " "))
                If Len(betweenYears) > 0 Then authorText = betweenYears
            End If
            previousYearEnd = match.FirstIndex + match.Length

            anchor = ""
            suffixedAnchor = ""
            count = 0
            suffixedCount = 0
            For Each item In items
                If item(0) = match.SubMatches(0) Then
                    If Len(authorText) = 0 Or GbTMatchAuthor(authorText, item(1)) Then
                        count = count + 1
                        anchor = item(2)
                        If Len(match.SubMatches(1)) > 0 And Len(anchor) > 0 Then
                            If GbTMatches(item(3), "\b" & match.Value & "\b").Count > 0 Then
                                suffixedCount = suffixedCount + 1
                                suffixedAnchor = anchor
                            End If
                        End If
                    End If
                End If
            Next item

            If count <> 1 Then
                anchor = ""
                If suffixedCount = 1 Then anchor = suffixedAnchor
            End If

            If Len(anchor) > 0 Then
                links.Add Array(group.FirstIndex + match.FirstIndex, match.Length, anchor)
            End If
        Next match
    Next group
End Sub

Private Sub GbTLinkFields(ByVal fields As Collection, ByVal bibliography As Field, _
    ByVal debugging As Boolean, ByVal notify As Boolean)

    Dim entries As New Collection, numberEntries As Object, titleCache As Object
    Set numberEntries = CreateDict()
    Set titleCache = CreateDict()
    GbTLoadBibliography bibliography, entries, numberEntries

    Dim citationField As Field, result As Range, hit As Range
    Dim links As Collection, link As Variant, citationLink As Hyperlink
    Dim text As String, i As Long, linkedCount As Long, skippedCount As Long
    Dim originalColor As Long, originalUnderline As Long
    Dim originalSuper As Long, originalSub As Long

    For Each citationField In fields
        If citationField.Type = wdFieldAddin Then
            If InStr(citationField.Code.Text, "ADDIN ZOTERO_ITEM") > 0 Then
                Set result = citationField.Result
                text = result.Text

                If debugging Then
                    If MsgBox(text & vbCrLf & "Link this citation and continue?", _
                              vbYesNo + vbQuestion) = vbNo Then Exit For
                End If

                Set links = New Collection
                If result.Hyperlinks.Count = 0 And Len(text) = result.End - result.Start Then
                    If numberEntries.Count > 0 Then
                        GbTPlanNumbers GbTNormalize(text), numberEntries, links
                    Else
                        GbTPlanAuthorYears citationField, GbTNormalize(text), entries, titleCache, links
                    End If
                End If

                If links.Count = 0 Then skippedCount = skippedCount + 1
                For i = links.Count To 1 Step -1
                    link = links(i)
                    Set hit = result.Duplicate
                    hit.SetRange result.Start + CLng(link(0)), _
                        result.Start + CLng(link(0)) + CLng(link(1))

                    originalColor = hit.Font.Color
                    originalUnderline = hit.Font.Underline
                    originalSuper = hit.Font.Superscript
                    originalSub = hit.Font.Subscript

                    Set citationLink = hit.Document.Hyperlinks.Add(Anchor:=hit, _
                        Address:="", SubAddress:=CStr(link(2)))

                    With citationLink.Range.Font
                        If originalColor <> wdUndefined Then .Color = originalColor
                        If originalUnderline <> wdUndefined Then .Underline = originalUnderline
                        If originalSuper = True Then .Superscript = True
                        If originalSub = True Then .Subscript = True
                    End With
                    linkedCount = linkedCount + 1
                Next i
            End If
        End If
    Next citationField

    If notify Then
        MsgBox "Linked " & linkedCount & " citation markers." & vbCrLf & _
            "Citation fields skipped or unmatched: " & skippedCount, vbInformation
    End If
End Sub

'-------------------------------------------------------------------
' ZoteroLinkCitation Macro
'-------------------------------------------------------------------

' Collect fields from the main text, footnotes and endnotes.
' ActiveDocument.Fields only returns the fields of the main text story.
Private Function GetAllFields() As Collection
    Dim result As New Collection
    Dim stories As Variant, st As Variant
    Dim sr As Range, fld As Field

    stories = Array(wdMainTextStory, wdFootnotesStory, wdEndnotesStory)
    For Each st In stories
        Set sr = Nothing
        On Error Resume Next
        Set sr = ActiveDocument.StoryRanges(CLng(st))
        On Error GoTo 0
        If Not sr Is Nothing Then
            For Each fld In sr.Fields
                result.Add fld
            Next fld
        End If
    Next st

    Set GetAllFields = result
End Function

Public Sub ZoteroLinkCitationWithinSelection()
    On Error GoTo Failed
    If Selection.Fields.Count > 0 Then
        Dim originalRng As Range
        Set originalRng = Selection.Range

        Application.ScreenUpdating = False

        Dim targetFields As New Collection
        Dim fld As Field

        For Each fld In Selection.Fields
            targetFields.Add fld
        Next fld

        Call ZoteroLinkCitation(targetFields, False, False)

        ' Restore the original selection
        ActiveWindow.ScrollIntoView originalRng, True
        originalRng.Select

        Application.ScreenUpdating = True
    End If
    Exit Sub
Failed:
    Dim errorMessage As String
    errorMessage = Err.Description
    Application.ScreenUpdating = True
    MsgBox errorMessage, vbExclamation
End Sub

Public Sub ZoteroLinkCitationAll()
    On Error GoTo Failed
    Dim originalRng As Range
    Set originalRng = Selection.Range

    Dim debugging As Boolean
    debugging = (MsgBox("Do you want run in debug mode?", vbYesNo + vbQuestion, "Debug?") = vbYes)

    ' Disable screen updating for performance
    Application.ScreenUpdating = False

    Call ZoteroLinkCitation(GetAllFields(), debugging)

    ' Restore the original selection
    ActiveWindow.ScrollIntoView originalRng, True
    originalRng.Select

    ' Re-enable screen updating
    Application.ScreenUpdating = True
    Exit Sub
Failed:
    Dim errorMessage As String
    errorMessage = Err.Description
    Application.ScreenUpdating = True
    MsgBox errorMessage, vbExclamation
End Sub

Public Sub ZoteroLinkCitationAllNoPrompt()
    On Error GoTo Failed
    Dim originalRng As Range
    Set originalRng = Selection.Range

    Application.ScreenUpdating = False

    Call ZoteroLinkCitation(GetAllFields(), False, False)

    ActiveWindow.ScrollIntoView originalRng, True
    originalRng.Select

    Application.ScreenUpdating = True
    Exit Sub
Failed:
    Dim errorMessage As String
    errorMessage = Err.Description
    Application.ScreenUpdating = True
    MsgBox errorMessage, vbExclamation
End Sub

Private Sub ZoteroLinkCitation(ByVal targetFields As Collection, _
    Optional ByVal debugging As Boolean = False, Optional ByVal notify As Boolean = True)

    Dim bibField As Field, candidate As Field
    For Each candidate In ActiveDocument.Fields
        If candidate.Type = wdFieldAddin Then
            If InStr(candidate.Code.Text, "ADDIN ZOTERO_BIBL") > 0 Then
                Set bibField = candidate
                Exit For
            End If
        End If
    Next candidate

    If bibField Is Nothing Then
        MsgBox "No live Zotero bibliography field was found. Add the Zotero bibliography " & _
            "and keep Zotero citations stored as Fields.", vbExclamation
        Exit Sub
    End If

    GbTLinkFields targetFields, bibField, debugging, notify
End Sub

```
