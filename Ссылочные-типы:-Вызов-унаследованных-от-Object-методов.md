####  Переопределённый метод `ToString`
Вызов осуществляется через таблицу методов. Способ вызова - callvirt.
```csharp
employee.ToString();
```
```
IL_0169:  ldloc.s    employee
IL_016b:  callvirt   instance string [mscorlib]System.Object::ToString()
IL_0170:  pop
```
```assembly
 mov         ecx,dword ptr [ebp-64h]     ;employee
 mov         eax,dword ptr [ecx]  
 mov         eax,dword ptr [eax+28h]     ;указатель на список методов
 call        dword ptr [eax]             ;ToString
 mov         dword ptr [ebp-0B8h],eax    ;результат
```
####  Непереопределённые метод `Equals`
Вызов осуществляется также как и в случае переопределенного метода.
```csharp
employee.Equals(employee1);
```
```
IL_0171:  ldloc.s    employee
IL_0173:  ldloc.s    employee1
IL_0175:  callvirt   instance bool [mscorlib]System.Object::Equals(object)
IL_017a:  pop
```
```assembly
 mov         ecx,dword ptr [ebp-64h]     ;employee
 mov         edx,dword ptr [ebp-68h]     ;employee1
 mov         eax,dword ptr [ecx]  
 mov         eax,dword ptr [eax+28h]     ;указатель на список методов
 call        dword ptr [eax+4]           ;Equals
 mov         dword ptr [ebp-0BCh],eax    ;результат
```
