---
title: 将Word中的Zotero链接批量替换为引注域
slug: batch-replace-zotero-links-in-word-with-citation-fields-z10w3mh
url: /post/batch-replace-zotero-links-in-word-with-citation-fields-z10w3mh.html
date: '2026-12-23T17:40:10+08:00'
lastmod: '2026-12-23T18:02:39+08:00'
toc: true
isCJKLanguage: true
---



# 将Word中的Zotero链接批量替换为引注域

## 说明

### 基本用途

环境要求：Word+Zotero+加载项

内容要求：word中有zoteor链接，形如 ​`<a href="zotero://select/library/items/85JQBSUL">一篇示例期刊文章</a>`​，主要是​`zotero://select/library/items/85JQBSUL`

两份宏代码，一种是直接用引注替换链接，一种是将引注加在链接后，

![image](/images/image-20261223174628-3bw4gzv.png "替换前文字和链接")

![image](/images/image-20261223174520-tgi9y3d.png "替换提示")

![image](/images/image-20261223174601-bfeds0w.png "引注替换链接成功后效果")

![image](/images/image-20261223174749-bd4c9bk.png "链接添加引注后效果")

‍

### 其他注意项

使用时注意需要zotero启动着，还需要设置样式首选项。

如果配合文献矩阵[Zotero文献矩阵脚本生成器](https://stream-l.github.io/matrix-script-generator.html) 的项目链接，也就是zotero链接，交给AI，那AI就可以写出形如示范文字的带zotero链接的文本，然后使用宏批量替换就可以了。这样就可以避免AI长篇记忆全部元数据造成幻觉和bug

，并且也能节省token。

![image](/images/image-20261223174916-ylwztdd.png)

‍

### 如何在word中添加宏代码

宏代码复制到代码区域之后选择​`调试→编译`默认保存在Normal.dotm文件中。

![image](/images/image-20261223182248-29vushk.png)

如果没出现代码框就在Normal的模块右键选择插入模块，再继续即可。

![image](/images/image-20261223182419-x5t3toa.png)

编译后退出宏编辑器，再按​`Alt+F8`或从选项卡中找到“宏”选择指定的名称就可以了。

替换链接的宏代码的名称为​`ZoteroLinksReplace`​ ；添加引注的宏代码名称为​`ZoteroLinksAppend`

## 替换链接的宏代码​`ZoteroLinksReplace` 

```vbscript
Option Explicit

'======================================================================
'  ZoteroLinksReplace
'
'  REPLACE mode: turns every zotero:// link inside the current selection
'  into a real Zotero citation field in place, then asks Zotero to
'  refresh/format those fields.
'
'  Entry points (Word: Alt+F8):
'      ZoteroLinksReplace   - main macro
'      ZoteroRefreshDocument    - just tell Zotero to refresh this doc
'
'  Requires Zotero desktop 6.x / 7.x to be running.
'  How it talks to Zotero is documented in the README next to this file.
'======================================================================

Private Const URL_START As String = "zotero://"
Private Const WM_COPYDATA As Long = &H4A
Private Const CP_UTF8 As Long = 65001

Private Type COPYDATASTRUCT
    dwData As LongPtr
    cbData As Long
    lpData As LongPtr
End Type

Private Declare PtrSafe Function FindWindowW Lib "user32" ( _
    ByVal lpClassName As String, ByVal lpWindowName As String) As LongPtr
Private Declare PtrSafe Function EnumWindows Lib "user32" ( _
    ByVal lpEnumFunc As LongPtr, ByVal lParam As LongPtr) As Long
Private Declare PtrSafe Function GetClassNameW Lib "user32" ( _
    ByVal hwnd As LongPtr, ByVal lpClassName As String, _
    ByVal nMaxCount As Long) As Long
Private Declare PtrSafe Function EnumThreadWindows Lib "user32" ( _
    ByVal dwThreadId As Long, ByVal lpfn As LongPtr, ByVal lParam As LongPtr) As Long
Private Declare PtrSafe Function GetWindowThreadProcessId Lib "user32" ( _
    ByVal hwnd As LongPtr, ByRef lpdwProcessId As Long) As Long
Private Declare PtrSafe Function FindWindowExW Lib "user32" ( _
    ByVal hWndParent As LongPtr, ByVal hWndChildAfter As LongPtr, _
    ByVal lpszClass As String, ByVal lpszWindow As String) As LongPtr
Private Declare PtrSafe Function SendMessageW Lib "user32" ( _
    ByVal hwnd As LongPtr, ByVal wMsg As Long, ByVal wParam As LongPtr, _
    ByRef lParam As COPYDATASTRUCT) As LongPtr
Private Declare PtrSafe Function SetForegroundWindow Lib "user32" ( _
    ByVal hwnd As LongPtr) As Boolean
Private Declare PtrSafe Function WideCharToMultiByte Lib "kernel32" ( _
    ByVal CodePage As Long, ByVal dwflags As Long, _
    ByVal lpWideCharStr As LongPtr, ByVal cchWideChar As Long, _
    ByVal lpMultiByteStr As LongPtr, ByVal cchMultiByte As Long, _
    ByVal lpDefaultChar As LongPtr, ByVal lpUsedDefaultChar As LongPtr) As Long

Private g_hwndZotero As LongPtr
Private g_windowClass As String


'----------------------------------------------------------------------
'  Main macro
'----------------------------------------------------------------------
Public Sub ZoteroLinksReplace()
    Dim doc As Document
    Dim sel As Range

    Set doc = ActiveDocument

    ' No selection: offer to process the whole document.
    If Selection.Type = wdSelectionIP Then
        If MsgBox("No text is selected." & vbCrLf & vbCrLf & _
                  "Process the whole document?", _
                  vbYesNo + vbQuestion, "Zotero links -> citations") = vbNo Then
            Exit Sub
        End If
        Set sel = doc.Content
    Else
        Set sel = Selection.Range
    End If

    Dim starts() As Long
    Dim ends() As Long
    Dim texts() As String
    Dim n As Long
    n = 0
    CollectLinks doc, sel, starts, ends, texts, n

    If n = 0 Then
        MsgBox "No zotero:// link was found in the selection.", _
               vbInformation, "Zotero links -> citations (replace)"
        Exit Sub
    End If

    ' Resolve each link to a Zotero item URI
    Dim uris() As String
    Dim i As Long
    Dim bad As Long
    ReDim uris(1 To n)
    bad = 0
    For i = 1 To n
        uris(i) = ZoteroUriFromLink(texts(i))
        If Len(uris(i)) = 0 Then bad = bad + 1
    Next i

    If bad = n Then
        MsgBox "None of the " & n & " link(s) could be recognised as a Zotero item link." & vbCrLf & _
               "Supported: zotero://select/library/items/KEY, " & vbCrLf & _
               "zotero://select/groups/GID/items/KEY, zotero.org/users/0/items/KEY", _
               vbExclamation, "Zotero links -> citations (replace)"
        Exit Sub
    End If

    If bad > 0 Then
        If MsgBox(bad & " of " & n & " link(s) are not item links and will be skipped." & vbCrLf & _
                  "Continue with the remaining " & (n - bad) & "?", _
                  vbYesNo + vbQuestion, "Zotero links -> citations (replace)") = vbNo Then
            Exit Sub
        End If
    End If

    ' Process from the end of the selection backwards so earlier
    ' character positions stay valid while we rewrite the text.
    SortDescending starts, ends, texts, uris, n

    Dim done As Long
    done = 0
    For i = 1 To n
        If Len(uris(i)) > 0 Then
            If ReplaceLinkWithField(doc, starts(i), ends(i), uris(i)) Then
                done = done + 1
            End If
        End If
    Next i

    If done = 0 Then
        MsgBox "Could not insert any citation field.", vbExclamation, "Zotero links -> citations (replace)"
        Exit Sub
    End If

    If ZoteroSendCommand("refresh", False) Then
        MsgBox done & " link(s) replaced with Zotero citation fields." & vbCrLf & vbCrLf & _
               "Zotero has been asked to refresh the document." & vbCrLf & _
               "If this document has no Zotero document preferences yet, Zotero shows " & vbCrLf & _
               "its 'Document Preferences' dialog first - pick a citation style there." & vbCrLf & vbCrLf & _
               "If no citation text appears where the links were, make sure Zotero is running " & vbCrLf & _
               "and run ZoteroRefreshDocumentR (or Zotero's own Refresh button).", _
               vbInformation, "Zotero links -> citations (replace)"
    Else
        MsgBox done & " citation field(s) inserted, but Zotero could not be reached." & vbCrLf & _
               "Start Zotero, then run ZoteroRefreshDocument.", _
               vbExclamation, "Zotero links -> citations (replace)"
    End If
End Sub


'----------------------------------------------------------------------
'  Convenience: ask Zotero to refresh the active document
'----------------------------------------------------------------------
Public Sub ZoteroRefreshDocumentR()
    If ZoteroSendCommand("refresh", False) Then
        MsgBox "Zotero was asked to refresh this document.", _
               vbInformation, "Zotero refresh"
    Else
        MsgBox "Word could not talk to Zotero. Is Zotero running?", _
               vbExclamation, "Zotero refresh"
    End If
End Sub


'----------------------------------------------------------------------
'  Diagnostics: what would this macro do with the current selection?
'  Run this first when something does not work.
'----------------------------------------------------------------------
Public Sub ZoteroLinkDiagnosticsR()
    Dim doc As Document
    Dim where As Range
    Dim scopeName As String
    Dim starts() As Long
    Dim ends() As Long
    Dim texts() As String
    Dim n As Long
    Dim i As Long
    Dim uri As String
    Dim msg As String
    Dim isZotero7 As Boolean
    Dim hwnd As LongPtr

    Set doc = ActiveDocument
    If Selection.Type = wdSelectionIP Then
        Set where = doc.Content
        scopeName = "whole document"
    Else
        Set where = Selection.Range
        scopeName = "selection"
    End If

    hwnd = FindZoteroWindow(isZotero7)
    msg = "Zotero window: "
    If hwnd = 0 Then
        msg = msg & "NOT found (the macro will start zotero.exe instead)" & vbCrLf
    Else
        msg = msg & "found, class = " & g_windowClass & _
              IIf(isZotero7, " (Zotero 7+ payload)", " (Zotero 6 payload)") & vbCrLf
    End If

    CollectLinks doc, where, starts, ends, texts, n
    msg = msg & "Zotero links in " & scopeName & ": " & n & vbCrLf & vbCrLf

    For i = 1 To n
        uri = ZoteroUriFromLink(texts(i))
        msg = msg & i & ". " & texts(i) & vbCrLf
        If Len(uri) = 0 Then
            msg = msg & "    -> not an item link, would be skipped" & vbCrLf
        Else
            msg = msg & "    -> " & uri & vbCrLf
        End If
        If i >= 20 Then
            msg = msg & "... (" & (n - 20) & " more)" & vbCrLf
            Exit For
        End If
    Next i

    msg = msg & vbCrLf & "Zotero citation fields already in document: " & CountZoteroFields(doc)

    MsgBox msg, vbInformation, "Zotero link diagnostics"
End Sub


Private Function CountZoteroFields(ByVal doc As Document) As Long
    Dim fld As Field
    Dim n As Long
    Dim code As String

    On Error Resume Next
    For Each fld In doc.Fields
        code = fld.code.Text
        If InStr(1, code, "ADDIN ZOTERO_", vbTextCompare) > 0 Then n = n + 1
    Next fld
    CountZoteroFields = n
End Function


'----------------------------------------------------------------------
'  Collect zotero:// links inside a range
'----------------------------------------------------------------------
Private Sub CollectLinks(ByVal doc As Document, ByVal within As Range, _
                         ByRef starts() As Long, ByRef ends() As Long, _
                         ByRef texts() As String, ByRef n As Long)
    Dim h As Hyperlink
    Dim fld As Field
    Dim fr As Range
    Dim s As Long
    Dim e As Long
    Dim t As String

    ' 1) HYPERLINK fields first (a field must be replaced as a whole). In many
    '    documents the link text is a year, so the address only exists in the
    '    field instruction.
    For Each fld In doc.Fields
        Set fr = FieldSpan(fld)
        If fr.Start >= within.Start And fr.End <= within.End Then
            t = LinkTargetFromCode(fld.code.Text)
            If Len(t) > 0 Then
                s = fr.Start
                e = fr.End
                GrowOverParens doc, s, e
                If Not LinkOverlaps(starts, ends, n, s, e) Then
                    AddLink starts, ends, texts, n, s, e, t
                End If
            End If
        End If
    Next fld

    ' 2) Real hyperlink objects whose target is a zotero: link
    For Each h In doc.Hyperlinks
        If h.Range.Start >= within.Start And h.Range.End <= within.End Then
            If InStr(1, Trim$(h.Address), URL_START, vbTextCompare) = 1 Then
                s = h.Range.Start
                e = h.Range.End
                GrowOverParens doc, s, e
                If Not LinkOverlaps(starts, ends, n, s, e) Then
                    AddLink starts, ends, texts, n, s, e, Trim$(h.Address)
                End If
            End If
        End If
    Next h

    ' 3) Plain text that happens to contain zotero: links
    Dim search As Range
    Dim linkEnd As Long
    Dim pos As Long

    pos = within.Start
    Do While pos < within.End
        Set search = doc.Range(pos, within.End)
        With search.Find
            .ClearFormatting
            .Replacement.ClearFormatting
            .Text = URL_START
            .Forward = True
            .Wrap = wdFindStop
            .MatchCase = True
            .MatchWholeWord = False
            .MatchWildcards = False
            .Format = False
        End With
        If Not search.Find.Execute Then Exit Do

        linkEnd = ExtendToUrlEnd(doc, search.Start, within.End)

        s = search.Start
        e = linkEnd
        GrowOverParens doc, s, e
        If Not LinkOverlaps(starts, ends, n, s, e) Then
            AddLink starts, ends, texts, n, s, e, _
                    doc.Range(search.Start, linkEnd).Text
        End If

        If linkEnd <= pos Then Exit Do
        pos = linkEnd
    Loop
End Sub


' Word's Field object has no Range member; selecting the field is the only
' reliable way to get the span that includes the field markers.
Private Function FieldSpan(ByVal fld As Field) As Range
    fld.Select
    Set FieldSpan = Selection.Range
End Function


' The address inside a field instruction: HYPERLINK "zotero://..." \h
Private Function LinkTargetFromCode(ByVal code As String) As String
    Dim p As Long
    Dim q As Long
    Dim s As String

    p = InStr(1, code, URL_START, vbTextCompare)
    If p = 0 Then Exit Function
    s = Mid$(code, p)
    For q = 1 To Len(s)
        Select Case Mid$(s, q, 1)
            Case Chr$(34), " ", vbTab, vbCr, vbLf
                s = Left$(s, q - 1)
                Exit For
        End Select
    Next q
    LinkTargetFromCode = s
End Function


' Swallow a wrapping full-width (or half-width) parenthesis pair, so that a
' replacement also removes the brackets that the citation itself provides.
Private Sub GrowOverParens(ByVal doc As Document, ByRef s As Long, ByRef e As Long)
    Dim ch As String

    If s > 0 Then
        ch = doc.Range(s - 1, s).Text
        If ch = ChrW(&HFF08) Or ch = "(" Then s = s - 1
    End If
    If e < doc.Content.End Then
        ch = doc.Range(e, e + 1).Text
        If ch = ChrW(&HFF09) Or ch = ")" Then e = e + 1
    End If
End Sub


Private Sub AddLink(ByRef starts() As Long, ByRef ends() As Long, _
                    ByRef texts() As String, ByRef n As Long, _
                    ByVal s As Long, ByVal e As Long, ByVal t As String)
    If e <= s Then Exit Sub
    n = n + 1
    ReDim Preserve starts(1 To n)
    ReDim Preserve ends(1 To n)
    ReDim Preserve texts(1 To n)
    starts(n) = s
    ends(n) = e
    texts(n) = t
End Sub


Private Function LinkOverlaps(ByRef starts() As Long, ByRef ends() As Long, _
                              ByVal n As Long, ByVal s As Long, ByVal e As Long) As Boolean
    Dim i As Long
    For i = 1 To n
        If s < ends(i) And e > starts(i) Then
            LinkOverlaps = True
            Exit Function
        End If
    Next i
End Function


' Walk forward from a "zotero://" hit until a terminator character
Private Function ExtendToUrlEnd(ByVal doc As Document, ByVal startPos As Long, _
                                ByVal limitEnd As Long) As Long
    Dim p As Long
    Dim ch As String

    p = startPos + Len(URL_START)
    Do While p < limitEnd
        ch = doc.Range(p, p + 1).Text
        If Len(ch) = 0 Then Exit Do
        If IsUrlTerminator(ch) Then Exit Do
        p = p + 1
        If p - startPos > 300 Then Exit Do
    Loop
    ExtendToUrlEnd = p
End Function


Private Function IsUrlTerminator(ByVal ch As String) As Boolean
    Select Case ch
        Case " ", vbTab, vbCr, vbLf, Chr(11), Chr(12), Chr(7), _
             Chr(19), Chr(20), Chr(21), Chr(13), Chr(10)
            IsUrlTerminator = True
        Case ")", "]", "}", ">", """", "'", "|"
            IsUrlTerminator = True
        Case ",", ";", ":", "!", "?", "*", "\"
            IsUrlTerminator = True
        Case ChrW(&HFF0C), ChrW(&H3002), ChrW(&HFF1B), ChrW(&HFF1A), ChrW(&HFF09), _
             ChrW(&H3011), ChrW(&H300D), ChrW(&H300B), ChrW(&H3001), ChrW(&HFF01), _
             ChrW(&HFF1F), ChrW(&H2026), ChrW(&H201D), ChrW(&H2019)
            IsUrlTerminator = True
    End Select
End Function


'----------------------------------------------------------------------
'  zotero:// link (or plain http zotero.org URI) -> canonical item URI
'----------------------------------------------------------------------
Private Function ZoteroUriFromLink(ByVal s As String) As String
    Dim q As Long
    Dim key As String
    Dim grp As String
    Dim parts As String
    Dim slashPos As Long

    s = Trim$(s)
    ' strip trailing punctuation that Find may have swallowed
    Do While Len(s) > 0
        If InStr(" .,;:!?)>""'", Right$(s, 1)) = 0 Then Exit Do
        s = Left$(s, Len(s) - 1)
    Loop
    If Len(s) = 0 Then Exit Function

    If InStr(1, s, "zotero://select/groups/", vbTextCompare) = 1 Then
        parts = Mid$(s, Len("zotero://select/groups/") + 1)
        q = InStr(1, parts, "/items/", vbTextCompare)
        If q = 0 Then Exit Function
        grp = Left$(parts, q - 1)
        key = CleanKey(Mid$(parts, q + Len("/items/")))
        If IsDigits(grp) And Len(key) > 0 Then
            ZoteroUriFromLink = "http://zotero.org/groups/" & grp & "/items/" & key
        End If

    ElseIf InStr(1, s, "zotero://select/library/items/", vbTextCompare) = 1 Then
        key = CleanKey(Mid$(s, Len("zotero://select/library/items/") + 1))
        If Len(key) > 0 Then
            ZoteroUriFromLink = "http://zotero.org/users/0/items/" & key
        End If

    ElseIf InStr(1, s, "zotero://select/items/", vbTextCompare) = 1 Then
        ' legacy form: zotero://select/items/1_KEY
        parts = Mid$(s, Len("zotero://select/items/") + 1)
        q = InStr(parts, "_")
        If q > 0 Then
            key = CleanKey(Mid$(parts, q + 1))
            If Len(key) > 0 Then
                ZoteroUriFromLink = "http://zotero.org/users/0/items/" & key
            End If
        End If

    ElseIf InStr(1, s, "/items/", vbTextCompare) > 0 And _
           (InStr(1, s, "zotero.org/", vbTextCompare) > 0) Then
        key = CleanKey(Mid$(s, InStrRev(s, "/items/") + Len("/items/")))
        If Len(key) = 0 Then Exit Function
        If InStr(1, s, "/groups/", vbTextCompare) > 0 Then
            q = InStr(1, s, "/groups/", vbTextCompare) + Len("/groups/")
            slashPos = InStr(q, s, "/")
            If slashPos = 0 Then slashPos = Len(s) + 1
            grp = Mid$(s, q, slashPos - q)
            If IsDigits(grp) Then
                ZoteroUriFromLink = "http://zotero.org/groups/" & grp & "/items/" & key
            End If
        Else
            ZoteroUriFromLink = "http://zotero.org/users/0/items/" & key
        End If
    End If
End Function


Private Function CleanKey(ByVal s As String) As String
    Dim i As Long
    Dim c As String
    Dim out As String

    s = UCase$(Trim$(s))
    For i = 1 To Len(s)
        c = Mid$(s, i, 1)
        If (c >= "A" And c <= "Z") Or (c >= "0" And c <= "9") Then
            out = out & c
            If Len(out) = 8 Then Exit For
        End If
    Next i
    If Len(out) = 8 Then CleanKey = out
End Function


Private Function IsDigits(ByVal s As String) As Boolean
    Dim i As Long
    If Len(s) = 0 Then Exit Function
    For i = 1 To Len(s)
        If Mid$(s, i, 1) < "0" Or Mid$(s, i, 1) > "9" Then Exit Function
    Next i
    IsDigits = True
End Function


'----------------------------------------------------------------------
'  Build the field code for one citation.
'  Deliberately minimal: Zotero resolves the item from "uris", looks up
'  the CSL data itself and rewrites the code with the full JSON during
'  refresh. Keeping the initial code short avoids Word's field-code
'  length limits.
'
'  The leading " ADDIN ZOTERO_" prefix and the trailing space are
'  required: libzoteroWinWordIntegration.dll looks for the literal
'  " ADDIN ZOTERO_" at the start of the field code (field.cpp,
'  FIELD_PREFIXES) and trims one trailing space.
'----------------------------------------------------------------------
Private Function CitationFieldCode(ByVal uri As String) As String
    Dim q As String
    q = Chr$(34)

    CitationFieldCode = " ADDIN ZOTERO_ITEM CSL_CITATION {" & _
        q & "citationID" & q & ":" & q & NewCitationId() & q & "," & _
        q & "citationItems" & q & ":[{" & q & "uris" & q & ":[" & q & uri & q & "]}]" & _
        "} "
End Function


Private Function NewCitationId() As String
    Dim i As Long
    Dim s As String
    Dim chars As String
    Static seeded As Boolean
    Static counter As Long

    ' Seed once: calling Randomize on every insert can hand out identical
    ' ids when several fields are created within the same timer tick.
    If Not seeded Then
        Randomize
        seeded = True
    End If
    counter = counter + 1

    chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789"
    For i = 1 To 4
        s = s & Mid$(chars, Int(Rnd * Len(chars)) + 1, 1)
    Next i
    ' First half from a counter -> unique inside one macro run
    s = Right$("0000" & CStr(counter Mod 10000), 4) & s
    NewCitationId = s
End Function


'----------------------------------------------------------------------
'  Leave the link in place and tag a citation field right behind it
'----------------------------------------------------------------------
Private Function ZoteroFieldNear(ByVal doc As Document, ByVal pos As Long) As Boolean
    Dim f As Field
    Dim p As Long
    Dim r As Long

    On Error Resume Next
    For Each f In doc.Fields
        If InStr(1, f.code.Text, "ADDIN ZOTERO_", vbTextCompare) > 0 Then
            p = f.code.Start
            r = f.Result.End
            If (p >= pos - 8 And p <= pos + 2) Or (r >= pos - 2 And r <= pos + 8) Then
                ZoteroFieldNear = True
                Exit Function
            End If
        End If
    Next f
    ZoteroFieldNear = False
End Function

Private Function ReplaceLinkWithField(ByVal doc As Document, _
                                     ByVal s As Long, ByVal e As Long, _
                                     ByVal uri As String) As Boolean
    Dim r As Range
    Dim ins As Range
    Dim fld As Field
    Dim code As String

    On Error GoTo failed

    ' Drop the link (deleting the whole range also removes a HYPERLINK field
    ' and its markers), then put the field where it was.
    Set r = doc.Range(s, e)
    Set ins = doc.Range(r.Start, r.Start)
    r.Delete
    Set ins = doc.Range(ins.Start, ins.Start)

    code = CitationFieldCode(uri)
    ' Do not add a second field where the link was already converted.
    If ZoteroFieldNear(doc, ins.Start) Then
        ReplaceLinkWithField = True
        Exit Function
    End If

    ' Create the field the way Zotero itself does (wdFieldQuote), then put the
    ' real code in. Fields made as wdFieldEmpty/AddIn give Word unreliable
    ' result ranges, and Zotero then appends its text instead of replacing it.
    Set fld = doc.Fields.Add(ins, 35, "ZOTERO_CITATION", False)
    fld.code.Text = code

    ' No placeholder text: the field stays empty until Zotero formats it.
    fld.ShowCodes = False
    fld.Result.Text = ""
    On Error GoTo failed

    ReplaceLinkWithField = True
    Exit Function

failed:
    ReplaceLinkWithField = False
End Function


Private Sub SortDescending(ByRef starts() As Long, ByRef ends() As Long, _
                           ByRef texts() As String, ByRef uris() As String, _
                           ByVal n As Long)
    Dim i As Long, j As Long
    Dim ts As Long, te As Long
    Dim tt As String, tu As String

    For i = 2 To n
        ts = starts(i): te = ends(i): tt = texts(i): tu = uris(i)
        j = i - 1
        Do While j >= 1
            If starts(j) >= ts Then Exit Do
            starts(j + 1) = starts(j)
            ends(j + 1) = ends(j)
            texts(j + 1) = texts(j)
            uris(j + 1) = uris(j)
            j = j - 1
        Loop
        starts(j + 1) = ts
        ends(j + 1) = te
        texts(j + 1) = tt
        uris(j + 1) = tu
    Next i
End Sub


'----------------------------------------------------------------------
'  Word <-> Zotero transport (same protocol as Zotero's own Zotero.dotm)
'----------------------------------------------------------------------
Private Function ZoteroSendCommand(ByVal cmd As String, ByVal bringToFront As Boolean) As Boolean
    Dim hwnd As LongPtr
    Dim isZotero7 As Boolean

    Dim docPath As String
    If ActiveDocument.Path <> "" Then
        docPath = ActiveDocument.Path & Application.PathSeparator & ActiveDocument.Name
    Else
        docPath = ActiveDocument.Name
    End If
    docPath = Replace(docPath, """", """""")

    Dim args As String
    args = "-silent -ZoteroIntegrationAgent WinWord -ZoteroIntegrationCommand " & cmd & _
           " -ZoteroIntegrationDocument """ & docPath & """" & _
           " -ZoteroIntegrationTemplateVersion 1"

    hwnd = FindZoteroWindow(isZotero7)
    If hwnd = 0 Then
        ' No integration window found: start zotero.exe with the same
        ' arguments instead. A running instance picks them up through its
        ' own single-instance forwarding.
        ZoteroSendCommand = ZoteroLaunch(args)
        Exit Function
    End If

    If bringToFront Then Call SetForegroundWindow(hwnd)

    Dim a As String
    a = "zotero.exe " & args & Chr$(0) & "C:\"

    Dim cds As COPYDATASTRUCT
    Dim buf() As Byte
    Dim nBytes As Long

    If isZotero7 Then
        ' Zotero 7 (Firefox 115+): UTF-16 payload, dwData = 2
        cds.dwData = 2
        cds.cbData = LenB(a)
        cds.lpData = StrPtr(a)
    Else
        ' Zotero 6: UTF-8 payload, dwData = 1
        nBytes = WideCharToMultiByte(CP_UTF8, 0, StrPtr(a), -1, 0, 0, 0, 0)
        If nBytes <= 1 Then Exit Function
        ReDim buf(1 To nBytes) As Byte
        Call WideCharToMultiByte(CP_UTF8, 0, StrPtr(a), -1, VarPtr(buf(1)), nBytes, 0, 0)
        cds.dwData = 1
        cds.cbData = nBytes
        cds.lpData = VarPtr(buf(1))
    End If

    Call SendMessageW(hwnd, WM_COPYDATA, 0, cds)
    ZoteroSendCommand = True
End Function


'----------------------------------------------------------------------
'  Fallback transport: let zotero.exe parse the very same arguments.
'  The single-instance handler forwards them to the running Zotero.
'----------------------------------------------------------------------
Private Function ZoteroLaunch(ByVal args As String) As Boolean
    Dim sh As Object
    Dim exePath As String

    On Error Resume Next
    Set sh = CreateObject("WScript.Shell")
    exePath = sh.RegRead( _
        "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\zotero.exe\")
    If Len(exePath) = 0 Then
        exePath = sh.RegRead( _
            "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\zotero.exe\")
    End If
    On Error GoTo failed

    If Len(exePath) = 0 Then
        exePath = "zotero.exe"
    Else
        exePath = """" & exePath & """"
    End If

    Call sh.Run(exePath & " " & args, 0, False)
    ZoteroLaunch = True
    Exit Function

failed:
    ZoteroLaunch = False
End Function


Private Function FindZoteroWindow(ByRef isZotero7 As Boolean) As LongPtr
    Dim h As LongPtr

    g_windowClass = ""

    ' Zotero 6 style window
    h = FindWindowW("ZoteroMessageWindow", vbNullString)
    If h <> 0 Then
        isZotero7 = False
        g_windowClass = "ZoteroMessageWindow"
        FindZoteroWindow = h
        Exit Function
    End If

    ' Zotero 7+: hidden window "Mozilla_zotero_<profile>_RemoteWindow".
    ' 1st try: any top-level window of that class
    isZotero7 = True
    g_hwndZotero = 0
    Call EnumWindows(AddressOf EnumWindowsProc, 0&)
    If g_hwndZotero <> 0 Then
        FindZoteroWindow = g_hwndZotero
        Exit Function
    End If

    ' 2nd try (what Zotero's own Zotero.bas does): find a Mozilla window,
    ' then walk that thread's windows
    h = FindWindowW("MozillaWindowClass", vbNullString)
    Do While h <> 0
        FindZoteroWindow = FindRemoteWindowOfThread(h)
        If FindZoteroWindow <> 0 Then Exit Function
        h = FindWindowExW(0, h, "MozillaWindowClass", vbNullString)
    Loop
End Function


Private Function FindRemoteWindowOfThread(ByVal hwnd As LongPtr) As LongPtr
    Dim tid As Long
    Dim pid As Long

    tid = GetWindowThreadProcessId(hwnd, pid)
    g_hwndZotero = 0
    Call EnumThreadWindows(tid, AddressOf EnumWindowsProc, 0&)
    FindRemoteWindowOfThread = g_hwndZotero
End Function


Private Function EnumWindowsProc(ByVal hwnd As LongPtr, ByVal lParam As LongPtr) As Long
    Dim cls As String * 256
    Dim n As Long
    Dim s As String

    n = GetClassNameW(hwnd, cls, 255)
    If n > 0 Then
        s = Left$(cls, n)
        If InStr(1, s, "Mozilla_zotero_", vbTextCompare) > 0 And _
           InStr(1, s, "RemoteWindow", vbTextCompare) > 0 Then
            g_hwndZotero = hwnd
            g_windowClass = s
            EnumWindowsProc = 0
            Exit Function
        End If
    End If
    EnumWindowsProc = 1
End Function

```

‍

‍

## 添加链接的宏代码​`ZoteroLinksAppend`

```vbscript
Option Explicit

'======================================================================
'  ZoteroLinksAppend
'
'  APPEND mode: keeps every zotero:// link inside the current selection
'  and appends a real Zotero citation field right behind it, then asks
'  Zotero to refresh/format those fields.
'
'  Entry points (Word: Alt+F8):
'      ZoteroLinksAppend   - main macro
'      ZoteroRefreshDocument    - just tell Zotero to refresh this doc
'
'  Requires Zotero desktop 6.x / 7.x to be running.
'  How it talks to Zotero is documented in the README next to this file.
'======================================================================

Private Const URL_START As String = "zotero://"
Private Const WM_COPYDATA As Long = &H4A
Private Const CP_UTF8 As Long = 65001

Private Type COPYDATASTRUCT
    dwData As LongPtr
    cbData As Long
    lpData As LongPtr
End Type

Private Declare PtrSafe Function FindWindowW Lib "user32" ( _
    ByVal lpClassName As String, ByVal lpWindowName As String) As LongPtr
Private Declare PtrSafe Function EnumWindows Lib "user32" ( _
    ByVal lpEnumFunc As LongPtr, ByVal lParam As LongPtr) As Long
Private Declare PtrSafe Function GetClassNameW Lib "user32" ( _
    ByVal hwnd As LongPtr, ByVal lpClassName As String, _
    ByVal nMaxCount As Long) As Long
Private Declare PtrSafe Function EnumThreadWindows Lib "user32" ( _
    ByVal dwThreadId As Long, ByVal lpfn As LongPtr, ByVal lParam As LongPtr) As Long
Private Declare PtrSafe Function GetWindowThreadProcessId Lib "user32" ( _
    ByVal hwnd As LongPtr, ByRef lpdwProcessId As Long) As Long
Private Declare PtrSafe Function FindWindowExW Lib "user32" ( _
    ByVal hWndParent As LongPtr, ByVal hWndChildAfter As LongPtr, _
    ByVal lpszClass As String, ByVal lpszWindow As String) As LongPtr
Private Declare PtrSafe Function SendMessageW Lib "user32" ( _
    ByVal hwnd As LongPtr, ByVal wMsg As Long, ByVal wParam As LongPtr, _
    ByRef lParam As COPYDATASTRUCT) As LongPtr
Private Declare PtrSafe Function SetForegroundWindow Lib "user32" ( _
    ByVal hwnd As LongPtr) As Boolean
Private Declare PtrSafe Function WideCharToMultiByte Lib "kernel32" ( _
    ByVal CodePage As Long, ByVal dwflags As Long, _
    ByVal lpWideCharStr As LongPtr, ByVal cchWideChar As Long, _
    ByVal lpMultiByteStr As LongPtr, ByVal cchMultiByte As Long, _
    ByVal lpDefaultChar As LongPtr, ByVal lpUsedDefaultChar As LongPtr) As Long

Private g_hwndZotero As LongPtr
Private g_windowClass As String


'----------------------------------------------------------------------
'  Main macro
'----------------------------------------------------------------------
Public Sub ZoteroLinksAppend()
    Dim doc As Document
    Dim sel As Range

    Set doc = ActiveDocument

    ' No selection: offer to process the whole document.
    If Selection.Type = wdSelectionIP Then
        If MsgBox("No text is selected." & vbCrLf & vbCrLf & _
                  "Process the whole document?", _
                  vbYesNo + vbQuestion, "Zotero links -> citations") = vbNo Then
            Exit Sub
        End If
        Set sel = doc.Content
    Else
        Set sel = Selection.Range
    End If

    Dim starts() As Long
    Dim ends() As Long
    Dim texts() As String
    Dim n As Long
    n = 0
    CollectLinks doc, sel, starts, ends, texts, n

    If n = 0 Then
        MsgBox "No zotero:// link was found in the selection.", _
               vbInformation, "Zotero links -> citations (append)"
        Exit Sub
    End If

    ' Resolve each link to a Zotero item URI
    Dim uris() As String
    Dim i As Long
    Dim bad As Long
    ReDim uris(1 To n)
    bad = 0
    For i = 1 To n
        uris(i) = ZoteroUriFromLink(texts(i))
        If Len(uris(i)) = 0 Then bad = bad + 1
    Next i

    If bad = n Then
        MsgBox "None of the " & n & " link(s) could be recognised as a Zotero item link." & vbCrLf & _
               "Supported: zotero://select/library/items/KEY, " & vbCrLf & _
               "zotero://select/groups/GID/items/KEY, zotero.org/users/0/items/KEY", _
               vbExclamation, "Zotero links -> citations (append)"
        Exit Sub
    End If

    If bad > 0 Then
        If MsgBox(bad & " of " & n & " link(s) are not item links and will be skipped." & vbCrLf & _
                  "Continue with the remaining " & (n - bad) & "?", _
                  vbYesNo + vbQuestion, "Zotero links -> citations (append)") = vbNo Then
            Exit Sub
        End If
    End If

    ' Process from the end of the selection backwards so earlier
    ' character positions stay valid while we rewrite the text.
    SortDescending starts, ends, texts, uris, n

    Dim done As Long
    done = 0
    For i = 1 To n
        If Len(uris(i)) > 0 Then
            If InsertCitationAfterLink(doc, ends(i), uris(i)) Then
                done = done + 1
            End If
        End If
    Next i

    If done = 0 Then
        MsgBox "Could not insert any citation field.", vbExclamation, "Zotero links -> citations (append)"
        Exit Sub
    End If

    If ZoteroSendCommand("refresh", False) Then
        MsgBox done & " link(s) kept, with a Zotero citation field placed right after each." & vbCrLf & vbCrLf & _
               "Zotero has been asked to refresh the document." & vbCrLf & _
               "If this document has no Zotero document preferences yet, Zotero shows " & vbCrLf & _
               "its 'Document Preferences' dialog first - pick a citation style there." & vbCrLf & vbCrLf & _
               "If no citation text appears after the links, make sure Zotero is running " & vbCrLf & _
               "and run ZoteroRefreshDocument (or Zotero's own Refresh button).", _
               vbInformation, "Zotero links -> citations (append)"
    Else
        MsgBox done & " citation field(s) inserted after the links, but Zotero could not be reached." & vbCrLf & _
               "Start Zotero, then run ZoteroRefreshDocument.", _
               vbExclamation, "Zotero links -> citations (append)"
    End If
End Sub


'----------------------------------------------------------------------
'  Convenience: ask Zotero to refresh the active document
'----------------------------------------------------------------------
Public Sub ZoteroRefreshDocument()
    If ZoteroSendCommand("refresh", False) Then
        MsgBox "Zotero was asked to refresh this document.", _
               vbInformation, "Zotero refresh"
    Else
        MsgBox "Word could not talk to Zotero. Is Zotero running?", _
               vbExclamation, "Zotero refresh"
    End If
End Sub


'----------------------------------------------------------------------
'  Diagnostics: what would this macro do with the current selection?
'  Run this first when something does not work.
'----------------------------------------------------------------------
Public Sub ZoteroLinkDiagnostics()
    Dim doc As Document
    Dim where As Range
    Dim scopeName As String
    Dim starts() As Long
    Dim ends() As Long
    Dim texts() As String
    Dim n As Long
    Dim i As Long
    Dim uri As String
    Dim msg As String
    Dim isZotero7 As Boolean
    Dim hwnd As LongPtr

    Set doc = ActiveDocument
    If Selection.Type = wdSelectionIP Then
        Set where = doc.Content
        scopeName = "whole document"
    Else
        Set where = Selection.Range
        scopeName = "selection"
    End If

    hwnd = FindZoteroWindow(isZotero7)
    msg = "Zotero window: "
    If hwnd = 0 Then
        msg = msg & "NOT found (the macro will start zotero.exe instead)" & vbCrLf
    Else
        msg = msg & "found, class = " & g_windowClass & _
              IIf(isZotero7, " (Zotero 7+ payload)", " (Zotero 6 payload)") & vbCrLf
    End If

    CollectLinks doc, where, starts, ends, texts, n
    msg = msg & "Zotero links in " & scopeName & ": " & n & vbCrLf & vbCrLf

    For i = 1 To n
        uri = ZoteroUriFromLink(texts(i))
        msg = msg & i & ". " & texts(i) & vbCrLf
        If Len(uri) = 0 Then
            msg = msg & "    -> not an item link, would be skipped" & vbCrLf
        Else
            msg = msg & "    -> " & uri & vbCrLf
        End If
        If i >= 20 Then
            msg = msg & "... (" & (n - 20) & " more)" & vbCrLf
            Exit For
        End If
    Next i

    msg = msg & vbCrLf & "Zotero citation fields already in document: " & CountZoteroFields(doc)

    MsgBox msg, vbInformation, "Zotero link diagnostics"
End Sub


Private Function CountZoteroFields(ByVal doc As Document) As Long
    Dim fld As Field
    Dim n As Long
    Dim code As String

    On Error Resume Next
    For Each fld In doc.Fields
        code = fld.code.Text
        If InStr(1, code, "ADDIN ZOTERO_", vbTextCompare) > 0 Then n = n + 1
    Next fld
    CountZoteroFields = n
End Function


'----------------------------------------------------------------------
'  Collect zotero:// links inside a range
'----------------------------------------------------------------------
Private Sub CollectLinks(ByVal doc As Document, ByVal within As Range, _
                         ByRef starts() As Long, ByRef ends() As Long, _
                         ByRef texts() As String, ByRef n As Long)
    Dim h As Hyperlink
    Dim fld As Field
    Dim fr As Range
    Dim s As Long
    Dim e As Long
    Dim t As String

    ' 1) HYPERLINK fields first (a field must be replaced as a whole). In many
    '    documents the link text is a year, so the address only exists in the
    '    field instruction.
    For Each fld In doc.Fields
        Set fr = FieldSpan(fld)
        If fr.Start >= within.Start And fr.End <= within.End Then
            t = LinkTargetFromCode(fld.code.Text)
            If Len(t) > 0 Then
                s = fr.Start
                e = fr.End
                GrowOverParens doc, s, e
                If Not LinkOverlaps(starts, ends, n, s, e) Then
                    AddLink starts, ends, texts, n, s, e, t
                End If
            End If
        End If
    Next fld

    ' 2) Real hyperlink objects whose target is a zotero: link
    For Each h In doc.Hyperlinks
        If h.Range.Start >= within.Start And h.Range.End <= within.End Then
            If InStr(1, Trim$(h.Address), URL_START, vbTextCompare) = 1 Then
                s = h.Range.Start
                e = h.Range.End
                GrowOverParens doc, s, e
                If Not LinkOverlaps(starts, ends, n, s, e) Then
                    AddLink starts, ends, texts, n, s, e, Trim$(h.Address)
                End If
            End If
        End If
    Next h

    ' 3) Plain text that happens to contain zotero: links
    Dim search As Range
    Dim linkEnd As Long
    Dim pos As Long

    pos = within.Start
    Do While pos < within.End
        Set search = doc.Range(pos, within.End)
        With search.Find
            .ClearFormatting
            .Replacement.ClearFormatting
            .Text = URL_START
            .Forward = True
            .Wrap = wdFindStop
            .MatchCase = True
            .MatchWholeWord = False
            .MatchWildcards = False
            .Format = False
        End With
        If Not search.Find.Execute Then Exit Do

        linkEnd = ExtendToUrlEnd(doc, search.Start, within.End)

        s = search.Start
        e = linkEnd
        GrowOverParens doc, s, e
        If Not LinkOverlaps(starts, ends, n, s, e) Then
            AddLink starts, ends, texts, n, s, e, _
                    doc.Range(search.Start, linkEnd).Text
        End If

        If linkEnd <= pos Then Exit Do
        pos = linkEnd
    Loop
End Sub


' Word's Field object has no Range member; selecting the field is the only
' reliable way to get the span that includes the field markers.
Private Function FieldSpan(ByVal fld As Field) As Range
    fld.Select
    Set FieldSpan = Selection.Range
End Function


' The address inside a field instruction: HYPERLINK "zotero://..." \h
Private Function LinkTargetFromCode(ByVal code As String) As String
    Dim p As Long
    Dim q As Long
    Dim s As String

    p = InStr(1, code, URL_START, vbTextCompare)
    If p = 0 Then Exit Function
    s = Mid$(code, p)
    For q = 1 To Len(s)
        Select Case Mid$(s, q, 1)
            Case Chr$(34), " ", vbTab, vbCr, vbLf
                s = Left$(s, q - 1)
                Exit For
        End Select
    Next q
    LinkTargetFromCode = s
End Function


' Swallow a wrapping full-width (or half-width) parenthesis pair, so that a
' replacement also removes the brackets that the citation itself provides.
Private Sub GrowOverParens(ByVal doc As Document, ByRef s As Long, ByRef e As Long)
    Dim ch As String

    If s > 0 Then
        ch = doc.Range(s - 1, s).Text
        If ch = ChrW(&HFF08) Or ch = "(" Then s = s - 1
    End If
    If e < doc.Content.End Then
        ch = doc.Range(e, e + 1).Text
        If ch = ChrW(&HFF09) Or ch = ")" Then e = e + 1
    End If
End Sub


Private Sub AddLink(ByRef starts() As Long, ByRef ends() As Long, _
                    ByRef texts() As String, ByRef n As Long, _
                    ByVal s As Long, ByVal e As Long, ByVal t As String)
    If e <= s Then Exit Sub
    n = n + 1
    ReDim Preserve starts(1 To n)
    ReDim Preserve ends(1 To n)
    ReDim Preserve texts(1 To n)
    starts(n) = s
    ends(n) = e
    texts(n) = t
End Sub


Private Function LinkOverlaps(ByRef starts() As Long, ByRef ends() As Long, _
                              ByVal n As Long, ByVal s As Long, ByVal e As Long) As Boolean
    Dim i As Long
    For i = 1 To n
        If s < ends(i) And e > starts(i) Then
            LinkOverlaps = True
            Exit Function
        End If
    Next i
End Function


' Walk forward from a "zotero://" hit until a terminator character
Private Function ExtendToUrlEnd(ByVal doc As Document, ByVal startPos As Long, _
                                ByVal limitEnd As Long) As Long
    Dim p As Long
    Dim ch As String

    p = startPos + Len(URL_START)
    Do While p < limitEnd
        ch = doc.Range(p, p + 1).Text
        If Len(ch) = 0 Then Exit Do
        If IsUrlTerminator(ch) Then Exit Do
        p = p + 1
        If p - startPos > 300 Then Exit Do
    Loop
    ExtendToUrlEnd = p
End Function


Private Function IsUrlTerminator(ByVal ch As String) As Boolean
    Select Case ch
        Case " ", vbTab, vbCr, vbLf, Chr(11), Chr(12), Chr(7), _
             Chr(19), Chr(20), Chr(21), Chr(13), Chr(10)
            IsUrlTerminator = True
        Case ")", "]", "}", ">", """", "'", "|"
            IsUrlTerminator = True
        Case ",", ";", ":", "!", "?", "*", "\"
            IsUrlTerminator = True
        Case ChrW(&HFF0C), ChrW(&H3002), ChrW(&HFF1B), ChrW(&HFF1A), ChrW(&HFF09), _
             ChrW(&H3011), ChrW(&H300D), ChrW(&H300B), ChrW(&H3001), ChrW(&HFF01), _
             ChrW(&HFF1F), ChrW(&H2026), ChrW(&H201D), ChrW(&H2019)
            IsUrlTerminator = True
    End Select
End Function


'----------------------------------------------------------------------
'  zotero:// link (or plain http zotero.org URI) -> canonical item URI
'----------------------------------------------------------------------
Private Function ZoteroUriFromLink(ByVal s As String) As String
    Dim q As Long
    Dim key As String
    Dim grp As String
    Dim parts As String
    Dim slashPos As Long

    s = Trim$(s)
    ' strip trailing punctuation that Find may have swallowed
    Do While Len(s) > 0
        If InStr(" .,;:!?)>""'", Right$(s, 1)) = 0 Then Exit Do
        s = Left$(s, Len(s) - 1)
    Loop
    If Len(s) = 0 Then Exit Function

    If InStr(1, s, "zotero://select/groups/", vbTextCompare) = 1 Then
        parts = Mid$(s, Len("zotero://select/groups/") + 1)
        q = InStr(1, parts, "/items/", vbTextCompare)
        If q = 0 Then Exit Function
        grp = Left$(parts, q - 1)
        key = CleanKey(Mid$(parts, q + Len("/items/")))
        If IsDigits(grp) And Len(key) > 0 Then
            ZoteroUriFromLink = "http://zotero.org/groups/" & grp & "/items/" & key
        End If

    ElseIf InStr(1, s, "zotero://select/library/items/", vbTextCompare) = 1 Then
        key = CleanKey(Mid$(s, Len("zotero://select/library/items/") + 1))
        If Len(key) > 0 Then
            ZoteroUriFromLink = "http://zotero.org/users/0/items/" & key
        End If

    ElseIf InStr(1, s, "zotero://select/items/", vbTextCompare) = 1 Then
        ' legacy form: zotero://select/items/1_KEY
        parts = Mid$(s, Len("zotero://select/items/") + 1)
        q = InStr(parts, "_")
        If q > 0 Then
            key = CleanKey(Mid$(parts, q + 1))
            If Len(key) > 0 Then
                ZoteroUriFromLink = "http://zotero.org/users/0/items/" & key
            End If
        End If

    ElseIf InStr(1, s, "/items/", vbTextCompare) > 0 And _
           (InStr(1, s, "zotero.org/", vbTextCompare) > 0) Then
        key = CleanKey(Mid$(s, InStrRev(s, "/items/") + Len("/items/")))
        If Len(key) = 0 Then Exit Function
        If InStr(1, s, "/groups/", vbTextCompare) > 0 Then
            q = InStr(1, s, "/groups/", vbTextCompare) + Len("/groups/")
            slashPos = InStr(q, s, "/")
            If slashPos = 0 Then slashPos = Len(s) + 1
            grp = Mid$(s, q, slashPos - q)
            If IsDigits(grp) Then
                ZoteroUriFromLink = "http://zotero.org/groups/" & grp & "/items/" & key
            End If
        Else
            ZoteroUriFromLink = "http://zotero.org/users/0/items/" & key
        End If
    End If
End Function


Private Function CleanKey(ByVal s As String) As String
    Dim i As Long
    Dim c As String
    Dim out As String

    s = UCase$(Trim$(s))
    For i = 1 To Len(s)
        c = Mid$(s, i, 1)
        If (c >= "A" And c <= "Z") Or (c >= "0" And c <= "9") Then
            out = out & c
            If Len(out) = 8 Then Exit For
        End If
    Next i
    If Len(out) = 8 Then CleanKey = out
End Function


Private Function IsDigits(ByVal s As String) As Boolean
    Dim i As Long
    If Len(s) = 0 Then Exit Function
    For i = 1 To Len(s)
        If Mid$(s, i, 1) < "0" Or Mid$(s, i, 1) > "9" Then Exit Function
    Next i
    IsDigits = True
End Function


'----------------------------------------------------------------------
'  Build the field code for one citation.
'  Deliberately minimal: Zotero resolves the item from "uris", looks up
'  the CSL data itself and rewrites the code with the full JSON during
'  refresh. Keeping the initial code short avoids Word's field-code
'  length limits.
'
'  The leading " ADDIN ZOTERO_" prefix and the trailing space are
'  required: libzoteroWinWordIntegration.dll looks for the literal
'  " ADDIN ZOTERO_" at the start of the field code (field.cpp,
'  FIELD_PREFIXES) and trims one trailing space.
'----------------------------------------------------------------------
Private Function CitationFieldCode(ByVal uri As String) As String
    Dim q As String
    q = Chr$(34)

    CitationFieldCode = " ADDIN ZOTERO_ITEM CSL_CITATION {" & _
        q & "citationID" & q & ":" & q & NewCitationId() & q & "," & _
        q & "citationItems" & q & ":[{" & q & "uris" & q & ":[" & q & uri & q & "]}]" & _
        "} "
End Function


Private Function NewCitationId() As String
    Dim i As Long
    Dim s As String
    Dim chars As String
    Static seeded As Boolean
    Static counter As Long

    ' Seed once: calling Randomize on every insert can hand out identical
    ' ids when several fields are created within the same timer tick.
    If Not seeded Then
        Randomize
        seeded = True
    End If
    counter = counter + 1

    chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789"
    For i = 1 To 4
        s = s & Mid$(chars, Int(Rnd * Len(chars)) + 1, 1)
    Next i
    ' First half from a counter -> unique inside one macro run
    s = Right$("0000" & CStr(counter Mod 10000), 4) & s
    NewCitationId = s
End Function


'----------------------------------------------------------------------
'  Leave the link in place and tag a citation field right behind it
'----------------------------------------------------------------------
Private Function ZoteroFieldNear(ByVal doc As Document, ByVal pos As Long) As Boolean
    Dim f As Field
    Dim p As Long
    Dim r As Long

    On Error Resume Next
    For Each f In doc.Fields
        If InStr(1, f.code.Text, "ADDIN ZOTERO_", vbTextCompare) > 0 Then
            p = f.code.Start
            r = f.Result.End
            If (p >= pos - 8 And p <= pos + 2) Or (r >= pos - 2 And r <= pos + 8) Then
                ZoteroFieldNear = True
                Exit Function
            End If
        End If
    Next f
    ZoteroFieldNear = False
End Function

Private Function InsertCitationAfterLink(ByVal doc As Document, _
                                         ByVal e As Long, _
                                         ByVal uri As String) As Boolean
    Dim ins As Range
    Dim fld As Field
    Dim code As String
    Dim anchor As Long

    On Error GoTo failed

    ' The link itself is kept. One space keeps the formatted citation from
    ' sticking to the URL; the following text (if any) still follows the
    ' field, so no extra whitespace piles up.
    anchor = e
    If anchor > 1 Then
        Set ins = doc.Range(anchor, anchor)
        ins.Text = " "
        anchor = anchor + 1
    End If

    code = CitationFieldCode(uri)
    Set ins = doc.Range(anchor, anchor)
    ' Do not add a second field where the link was already converted.
    If ZoteroFieldNear(doc, ins.Start) Then
        InsertCitationAfterLink = True
        Exit Function
    End If

    ' Create the field the way Zotero itself does (wdFieldQuote), then put the
    ' real code in. Fields made as wdFieldEmpty/AddIn give Word unreliable
    ' result ranges, and Zotero then appends its text instead of replacing it.
    Set fld = doc.Fields.Add(ins, 35, "ZOTERO_CITATION", False)
    fld.code.Text = code

    ' No placeholder text: the field stays empty until Zotero formats it.
    fld.ShowCodes = False
    fld.Result.Text = ""
    On Error GoTo failed

    InsertCitationAfterLink = True
    Exit Function

failed:
    InsertCitationAfterLink = False
End Function


Private Sub SortDescending(ByRef starts() As Long, ByRef ends() As Long, _
                           ByRef texts() As String, ByRef uris() As String, _
                           ByVal n As Long)
    Dim i As Long, j As Long
    Dim ts As Long, te As Long
    Dim tt As String, tu As String

    For i = 2 To n
        ts = starts(i): te = ends(i): tt = texts(i): tu = uris(i)
        j = i - 1
        Do While j >= 1
            If starts(j) >= ts Then Exit Do
            starts(j + 1) = starts(j)
            ends(j + 1) = ends(j)
            texts(j + 1) = texts(j)
            uris(j + 1) = uris(j)
            j = j - 1
        Loop
        starts(j + 1) = ts
        ends(j + 1) = te
        texts(j + 1) = tt
        uris(j + 1) = tu
    Next i
End Sub


'----------------------------------------------------------------------
'  Word <-> Zotero transport (same protocol as Zotero's own Zotero.dotm)
'----------------------------------------------------------------------
Private Function ZoteroSendCommand(ByVal cmd As String, ByVal bringToFront As Boolean) As Boolean
    Dim hwnd As LongPtr
    Dim isZotero7 As Boolean

    Dim docPath As String
    If ActiveDocument.Path <> "" Then
        docPath = ActiveDocument.Path & Application.PathSeparator & ActiveDocument.Name
    Else
        docPath = ActiveDocument.Name
    End If
    docPath = Replace(docPath, """", """""")

    Dim args As String
    args = "-silent -ZoteroIntegrationAgent WinWord -ZoteroIntegrationCommand " & cmd & _
           " -ZoteroIntegrationDocument """ & docPath & """" & _
           " -ZoteroIntegrationTemplateVersion 1"

    hwnd = FindZoteroWindow(isZotero7)
    If hwnd = 0 Then
        ' No integration window found: start zotero.exe with the same
        ' arguments instead. A running instance picks them up through its
        ' own single-instance forwarding.
        ZoteroSendCommand = ZoteroLaunch(args)
        Exit Function
    End If

    If bringToFront Then Call SetForegroundWindow(hwnd)

    Dim a As String
    a = "zotero.exe " & args & Chr$(0) & "C:\"

    Dim cds As COPYDATASTRUCT
    Dim buf() As Byte
    Dim nBytes As Long

    If isZotero7 Then
        ' Zotero 7 (Firefox 115+): UTF-16 payload, dwData = 2
        cds.dwData = 2
        cds.cbData = LenB(a)
        cds.lpData = StrPtr(a)
    Else
        ' Zotero 6: UTF-8 payload, dwData = 1
        nBytes = WideCharToMultiByte(CP_UTF8, 0, StrPtr(a), -1, 0, 0, 0, 0)
        If nBytes <= 1 Then Exit Function
        ReDim buf(1 To nBytes) As Byte
        Call WideCharToMultiByte(CP_UTF8, 0, StrPtr(a), -1, VarPtr(buf(1)), nBytes, 0, 0)
        cds.dwData = 1
        cds.cbData = nBytes
        cds.lpData = VarPtr(buf(1))
    End If

    Call SendMessageW(hwnd, WM_COPYDATA, 0, cds)
    ZoteroSendCommand = True
End Function


'----------------------------------------------------------------------
'  Fallback transport: let zotero.exe parse the very same arguments.
'  The single-instance handler forwards them to the running Zotero.
'----------------------------------------------------------------------
Private Function ZoteroLaunch(ByVal args As String) As Boolean
    Dim sh As Object
    Dim exePath As String

    On Error Resume Next
    Set sh = CreateObject("WScript.Shell")
    exePath = sh.RegRead( _
        "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\zotero.exe\")
    If Len(exePath) = 0 Then
        exePath = sh.RegRead( _
            "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\zotero.exe\")
    End If
    On Error GoTo failed

    If Len(exePath) = 0 Then
        exePath = "zotero.exe"
    Else
        exePath = """" & exePath & """"
    End If

    Call sh.Run(exePath & " " & args, 0, False)
    ZoteroLaunch = True
    Exit Function

failed:
    ZoteroLaunch = False
End Function


Private Function FindZoteroWindow(ByRef isZotero7 As Boolean) As LongPtr
    Dim h As LongPtr

    g_windowClass = ""

    ' Zotero 6 style window
    h = FindWindowW("ZoteroMessageWindow", vbNullString)
    If h <> 0 Then
        isZotero7 = False
        g_windowClass = "ZoteroMessageWindow"
        FindZoteroWindow = h
        Exit Function
    End If

    ' Zotero 7+: hidden window "Mozilla_zotero_<profile>_RemoteWindow".
    ' 1st try: any top-level window of that class
    isZotero7 = True
    g_hwndZotero = 0
    Call EnumWindows(AddressOf EnumWindowsProc, 0&)
    If g_hwndZotero <> 0 Then
        FindZoteroWindow = g_hwndZotero
        Exit Function
    End If

    ' 2nd try (what Zotero's own Zotero.bas does): find a Mozilla window,
    ' then walk that thread's windows
    h = FindWindowW("MozillaWindowClass", vbNullString)
    Do While h <> 0
        FindZoteroWindow = FindRemoteWindowOfThread(h)
        If FindZoteroWindow <> 0 Then Exit Function
        h = FindWindowExW(0, h, "MozillaWindowClass", vbNullString)
    Loop
End Function


Private Function FindRemoteWindowOfThread(ByVal hwnd As LongPtr) As LongPtr
    Dim tid As Long
    Dim pid As Long

    tid = GetWindowThreadProcessId(hwnd, pid)
    g_hwndZotero = 0
    Call EnumThreadWindows(tid, AddressOf EnumWindowsProc, 0&)
    FindRemoteWindowOfThread = g_hwndZotero
End Function


Private Function EnumWindowsProc(ByVal hwnd As LongPtr, ByVal lParam As LongPtr) As Long
    Dim cls As String * 256
    Dim n As Long
    Dim s As String

    n = GetClassNameW(hwnd, cls, 255)
    If n > 0 Then
        s = Left$(cls, n)
        If InStr(1, s, "Mozilla_zotero_", vbTextCompare) > 0 And _
           InStr(1, s, "RemoteWindow", vbTextCompare) > 0 Then
            g_hwndZotero = hwnd
            g_windowClass = s
            EnumWindowsProc = 0
            Exit Function
        End If
    End If
    EnumWindowsProc = 1
End Function

```
