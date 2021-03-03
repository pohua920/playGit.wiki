寫入新增一段HTML

```
function addInsured(){
		var html='';
		html+='<tr name="addInsuredNum_'+(++addInsuredNum)+'">';
		html+='	<td><span style="color:#000000">被保險人'+addInsuredNum+'/商號名稱</span><input type="button" name="刪除" value="刪除" onclick="removeNode1('+addInsuredNum+')"/></td>';
		html+='	<td><input name="mainUI.insuredList['+(++insuredListNum)+'].insuredName" style="overflow-x:visible;overflow-y:visible;" type="text" /></td>';
		html+=' <s:hidden  name="mainUI.insuredList['+insuredListNum+'].insuredType" value="2"/>';
		html+='</tr>';
		html+='<tr name="addInsuredNum_'+addInsuredNum+'">';
		html+='	<td><span style="color:#000000">身分證字號/統一編號</span></td>';
		html+='	<td><input name="mainUI.insuredList['+insuredListNum+'].insuredId" style="overflow-x:visible;overflow-y:visible;" type="text" onblur="idVerify(this)"/>';
		html+=' <s:hidden  id="verifyId_'+insuredListNum+'" value=""/></td>';
		html+='</tr>';
        
        $('tbody[name="tb_insuranceFileTbody"] > tr:last-child').after(html);
	}



<tbody name="tb_insuranceFileTbody">
                <tr bgcolor="#CBE7FC">
                    <td colspan="2" align="center"><strong>被保險人<input type="button" value="增加被保險人" onclick="addInsured()">增加被保險人</button></strong></td>
                </tr>
                <tr>
                    <td><span style="color:red">*</span>被保險人1/商號名稱<br />
                        <input type="button" value="同要保人" onclick="sameWithGuarantor();" />
                    </td>
                    <td>
                        <input type="text" id="insuredName" name="mainUI.insuredList[0].insuredName" style="overflow-x:visible;overflow-y:visible;" />
                        <input type="hidden" name="mainUI.insuredList[0].insuredType" value="2">
                    </td>
                </tr>
```