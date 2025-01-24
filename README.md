
function czk(Search, Write, Type) gg.clearResults() gg.setVisible(false) gg.searchNumber(Search[1][1], Type) local count = gg.getResultCount() local result = gg.getResults(count) gg.clearResults() local data = {} local base = Search[1][2] if (count > 0) then for i, v in ipairs(result) do v.isUseful = true end for k=2, #Search do local tmp = {} local offset = Search[k][2] - base local num = Search[k][1] for i, v in ipairs(result) do tmp[#tmp+1] = {} tmp[#tmp].address = v.address + offset tmp[#tmp].flags = v.flags end tmp = gg.getValues(tmp) for i, v in ipairs(tmp) do if ( tostring(v.value) ~= tostring(num) ) then result[i].isUseful = false end end end for i, v in ipairs(result) do if (v.isUseful) then data[#data+1] = v.address end end if (#data > 0) then gg.toast('Results '..#data..' Edited') local t = {} local base = Search[1][2] for i=1, #data do for k, w in ipairs(Write) do offset = w[2] - base t[#t+1] = {} t[#t].address = data[i] + offset t[#t].flags = Type t[#t].value = w[1] if (w[3] == true) then local item = {} item[#item+1] = t[#t] item[#item].freeze = true gg.addListItems(item) end end end gg.setValues(t) else return false end else return false end end gg.toast("")
function SearchWrite(Search, Write, Type) gg.clearResults() gg.setVisible(false) gg.searchNumber(Search[1][1], Type) local count = gg.getResultCount() local result = gg.getResults(count) gg.clearResults() local data = {} local base = Search[1][2] if (count > 0) then for i, v in ipairs(result) do v.isUseful = true end for k=2, #Search do local tmp = {} local offset = Search[k][2] - base local num = Search[k][1] for i, v in ipairs(result) do tmp[#tmp+1] = {} tmp[#tmp].address = v.address + offset tmp[#tmp].flags = v.flags end tmp = gg.getValues(tmp) for i, v in ipairs(tmp) do if ( tostring(v.value) ~= tostring(num) ) then result[i].isUseful = false end end end for i, v in ipairs(result) do if (v.isUseful) then data[#data+1] = v.address end end if (#data > 0) then gg.toast('ᴠᴀʟᴜᴇ ғᴏᴜɴᴅ '..#data..' ᴇᴅɪᴛᴇᴅ✅') local t = {} local base = Search[1][2] for i=1, #data do for k, w in ipairs(Write) do offset = w[2] - base t[#t+1] = {} t[#t].address = data[i] + offset t[#t].flags = Type t[#t].value = w[1] if (w[3] == true) then local item = {} item[#item+1] = t[#t] item[#item].freeze = true gg.addListItems(item) end end end gg.setValues(t) else gg.alert('ᴠᴀʟᴜᴇ ɴᴏᴛ ғᴏᴜɴᴅ ᴛʀʏ ᴀɢᴀɪɴ!') return false end else gg.alert('ᴠᴀʟᴜᴇ ɴᴏᴛ ғᴏᴜɴᴅ ᴛʀʏ ᴀɢᴀɪɴ!') return false end end

function split(szFullString, szSeparator) local nFindStartIndex = 1 local nSplitIndex = 1 local nSplitArray = {} while true do local nFindLastIndex = string.find(szFullString, szSeparator, nFindStartIndex) if not nFindLastIndex then nSplitArray[nSplitIndex] = string.sub(szFullString, nFindStartIndex, string.len(szFullString)) break end nSplitArray[nSplitIndex] = string.sub(szFullString, nFindStartIndex, nFindLastIndex - 1) nFindStartIndex = nFindLastIndex + string.len(szSeparator) nSplitIndex = nSplitIndex + 1 end return nSplitArray end function xgxc(szpy, qmxg) for x = 1, #(qmxg) do xgpy = szpy + qmxg[x]["offset"] xglx = qmxg[x]["type"] xgsz = qmxg[x]["value"] xgdj = qmxg[x]["freeze"] if xgdj == nil or xgdj == "" then gg.setValues({[1] = {address = xgpy, flags = xglx, value = xgsz}}) else gg.addListItems({[1] = {address = xgpy, flags = xglx, freeze = xgdj, value = xgsz}}) end xgsl = xgsl + 1 xgjg = true end end function xqmnb(qmnb) gg.clearResults() gg.setVisible(false) gg.setRanges(qmnb[1]["memory"]) gg.searchNumber(qmnb[3]["value"], qmnb[3]["type"]) if gg.getResultCount() == 0 then gg.toast(qmnb[2]["name"] .. " Failed") else gg.refineNumber(qmnb[3]["value"], qmnb[3]["type"]) gg.refineNumber(qmnb[3]["value"], qmnb[3]["type"]) gg.refineNumber(qmnb[3]["value"], qmnb[3]["type"]) xxx=gg.getResultCount() if gg.getResultCount() == 0 then gg.toast(qmnb[2]["name"] .." Failed") else sl = gg.getResults(999999) sz = gg.getResultCount() xgsl = 0 if sz > 999999 then sz = 999999 end for i = 1, sz do pdsz = true for v = 4, #(qmnb) do if pdsz == true then pysz = {} pysz[1] = {} pysz[1].address = sl[i].address +
qmnb[v]["offset"] pysz[1].flags = qmnb[v]["type"] szpy = gg.getValues(pysz) pdpd = qmnb[v]["lv"] .. ";" .. szpy[1].value szpd = split(pdpd, ";") tzszpd = szpd[1] pyszpd = szpd[2] if tzszpd == pyszpd then pdjg = true pdsz = true else pdjg = false pdsz = false end end end if pdjg == true then szpy = sl[i].address xgxc(szpy, qmxg) end end if xgjg == true then gg.toast(qmnb[2]["name"] .. "\nFound: "..xxx.." Edited: " .. xgsl .. "") else gg.toast(qmnb[2]["name"] .. " Failed") end end end gg.clearResults()  end
function setvalue(address,flags,value) local tt={} tt[1]={} tt[1].address=address tt[1].flags=flags tt[1].value=value gg.setValues(tt) end

function Lib() end
function setvalue(address,flags,value) Lib('Modify address value(Address, value type, value to be modified)') local tt={} tt[1]={} tt[1].address=address tt[1].flags=flags tt[1].value=value gg.setValues(tt) end
function setValues(address, flags, value) gg.setValues({[1] = {address = address, flags = flags, value = value}}) end
function setvalue(address,flags,value)
local tt={} tt[1]={} tt[1].address=address tt[1].flags=flags tt[1].value=value gg.setValues(tt) end

function setvalue(address, flags, value)
    local tt = {}
    tt[1] = {}
    tt[1].address = address
    tt[1].flags = flags
    tt[1].value = value
    gg.setValues(tt)
end

function setvalue(address, value, comment)
    gg.setValues({[address] = value})
end

local HexPatches = {}
function HexPatches.MemoryPatch(Lib,Offset,Edit,Type)
local Ranges = gg.getRangesList(Lib)
local v = {}
v[1] = {}
v[1].address = Ranges[1].start + Offset
v[1].flags = Type
v[1].value = Edit.."r"
v[1].freeze = true
gg.setValues(v)
end

function  setvalue(address,flags,value)  local refinevalues={}  refinevalues[1]={}  refinevalues[1].address=address  refinevalues[1].flags=flags  refinevalues[1].value=value  gg.setValues(refinevalues)  end 
so = gg.getRangesList("libanogs.so")[1].start
HexPatches.MemoryPatch("libanogs.so", 0x118A28, "h00 00 80 D2 C0 03 5F D6", 32);
HexPatches.MemoryPatch("libanogs.so", 0x134EF8, "h00 00 80 D2 C0 03 5F D6", 32);
HexPatches.MemoryPatch("libanogs.so", 0x217F60, "h00 00 80 D2 C0 03 5F D6", 32);
HexPatches.MemoryPatch("libanogs.so", 0x23fB08, "h00 00 80 D2 C0 03 5F D6", 32);
HexPatches.MemoryPatch("libanogs.so", 0x2b58C0, "h00 00 80 D2 C0 03 5F D6", 32);
HexPatches.MemoryPatch("libanogs.so", 0x3BFCB0, "h00 00 80 D2 C0 03 5F D6", 32);
gg.toast("ʙʏᴘᴀꜱꜱ ᴀᴄᴛɪᴠᴀᴛᴇᴅ")

CODMVIP = 1

function home()
q = gg.choice({
"☠️𝚄𝙿𝙶𝚁𝙰𝙳𝙴𝙳 𝙵𝙴𝚃𝚂☠️",
"𝙴𝚇𝙸𝚃 𝚂𝙲𝚁𝙸𝙿𝚃𝚂𝚂",
}, nil, os.date"                  ┏━━━━━━━━━━━๑۩۩๑━━━━━━━━━━━┓\n                     😈𝚅𝙸𝙿 𝚂𝙲𝚁𝙸𝙿𝚃 𝙱𝚈:𝙲𝙷𝚁𝙸𝚂𝚃𝙸𝙰𝙽 𝙶𝚆𝙰𝙿𝙾😈 \n                                      🔸𝙶𝙰𝚁𝙴𝙽𝙰 𝟷.𝟼.𝟺9🔸ㅤ\n                  ┗━━━━━━━━━━━๑۩۩๑━━━━━━━━━━━┛\n                 📣  ᴏᴡɴᴇʀ:ᴄʜʀɪꜱᴛɪᴀɴ ɢᴡᴀᴘᴏ                                                                           🗓Date: %A, %B %d %Y \n                  ⏰Time: %I:%M %p")
if q == nil then else
if q == 1 then A2() end
if q == 2 then A3() end
if q == 3 then EXIT() end
end
CODMVIP = -1
end
 
function A2()
MultiMenu = gg.multiChoice({
"ＡＩＭＢＯＴＳ",
"ＮＯ ＲＥＣＯＩＬＳＳ",
"ＥＸＴＥＮＤ",
"ＷＡＬＬＨＡＣＫＳＳ",
"ＳＰＥＥＤＨＡＣＫＳＳ",
"ＮＯ ＳＰＲＥＡＤ",
"ＳＲ  ＲＡＰＩＤ",
"ＢＹＰＡＳＳ ＬＯＢＢＹＳ",
"ＮＯ ＳＨＡＫＥ",
"ＬＯＮＧ ＥＸ ＷＩＴＨ ＣＡＮＣＥＬ",
"ＮＯ ＲＥＬＯＡＤＳＳ",
"ＵＮＬＩ ＡＭＭＯＳＳ",
"ＢＵＦＦ ＤＡＭＡＧＥＳＳ",
"ＰＵＭＰ ＩＮＦＩＮＩＴＥ",
"ＳＮＯＷＢＯＡＲＤ ＵＰＧＲＡＤＥＤ",
"ＭＡＸ ＴＥＢＹＯＮ",
"ＩＮＦＩＮＩＴＥ ＳＬＩＤＥ",
" ʀᴀᴅᴀʀ ᴍᴀᴘ ",
"❌ʙᴀᴄᴋ ᴛᴏ ᴍᴀɪɴ ᴍᴇɴᴜ",
}, nil,"🔥sᴄʀɪᴘᴛ ғᴇᴀᴛᴜʀᴇs 🔥")
 if MultiMenu == nil then 
  else
  if MultiMenu[1] == true then
  menu1()
  end
  if MultiMenu[2] == true then
  menu2()
  end
  if MultiMenu[3] == true then
  menu3()
  end
  if MultiMenu[4] == true then
  menu4()
  end
    if MultiMenu[5] == true then
  menu5()
  end
    if MultiMenu[6] == true then
  menu6()
  end
  if MultiMenu[7] == true then
  menu7()
  end
  if MultiMenu[8] == true then
  menu8()
  end
  
    if MultiMenu[9] == true then
  menu9()
  end
  
      if MultiMenu[10] == true then
  menu10()
  end
  
       if MultiMenu[11] == true then
  menu11()
  end
  
         if MultiMenu[12] == true then
  menu12()
  end
  
        if MultiMenu[13] == true then
  menu13()
  end

        if MultiMenu[14] == true then
  menu14()
  end
  
         if MultiMenu[15] == true then
  menu15()
  end

  if MultiMenu[16] == true then
  menu16()
  end
  
    if MultiMenu[17] == true then
  menu17()
  end
  
      if MultiMenu[18] == true then
  menu18()
  end
 
  
  if MultiMenu[19] == true then
  home()
  end
  end
  MenuVisible = -1
  end
  
 function menu1()
 aimbot = gg.prompt({"ᴀɪᴍ ʟᴏᴄᴋ ᴀᴅᴊᴜsᴛ sᴇᴛᴛɪɴɢs [1; 150]"}, nil, {"number"})
unity = gg.getRangesList("libunity.so")[1].start 
setValues(unity + 0x846BD34, 4, "~A8 LDR S0, [PC,#0x8]")
setValues(unity + 0x846BD34 + 4, 4, "~A8 RET")
setValues(unity + 0x846BD34 + 8, 16, aimbot[1])
unity = gg.getRangesList("libunity.so")[1].start 
setValues(unity + 0x96F957C, 4, "~A8 LDR S0, [PC,#0x8]")
setValues(unity + 0x96F957C + 4, 4, "~A8 RET")
setValues(unity + 0x96F957C + 8, 16, aimbot[1])
gg.toast("ᴀᴄᴛɪᴠᴀᴛᴇ ᴀɪᴍʙᴏᴛ")
end

function menu2()
local so = gg.getRangesList('libunity.so')[1].start
  local py = 0x86578E4
  gg.setValues({{address = so + py, flags = gg.TYPE_QWORD, value =
 "h204C40BCC0035FD6"}})
gg.toast("ɴᴏ ʀᴇᴄᴏɪʟ ᴏɴ")
end

function menu3()
HexPatches.MemoryPatch("libunity.so", 0x861E394, "h200180D2C0035FD6", 32);
gg.toast("ʜɪᴛʙᴏx ᴏɴ")
end

function menu4()
HexPatches.MemoryPatch("libunity.so", 0x5B6DAA8, "h 1F 20 03 D5 E0 03 13 AA", 32);
gg.toast("ᴡᴀʟʟʜᴀᴄᴋ ɢʟᴏᴡ ᴏɴ")
end


function menu5()
so = gg.getRangesList('libunity.so')[1].start
py = 0x808A910
setvalue(so + py, 32, "h00 10 20 1E C0 03 5F D6")
gg.toast( "Speedwalk (no glitch)✓")
end

function menu6()
HexPatches.MemoryPatch("libunity.so", 0x8655FF8, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x8655FFC, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x8656000, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x86562A8, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x86562AC, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x97342FC, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x9734304, "h200180D2C0035FD6", 32);
 gg.toast("ɴᴏ sᴘʀᴇᴀᴅ")
 end
 

function menu7() 
il2cpp = gg.getRangesList("libunity.so")[1].start 
    Rapidfire1 = 0x970FC20
    Rapidfire2 = 0x8615678
    Rapidfire3 = 0x9720884
        setValues(il2cpp + Rapidfire1, 4, "~A8 LDR  S0, [PC,#0x8]")
        setValues(il2cpp + Rapidfire1 + 0x4, 4, "~A8 RET")
        setValues(il2cpp + Rapidfire1 + 0x8, 16, 0.0001)
        setValues(il2cpp + Rapidfire2, 4, "~A8 LDR  S0, [PC,#0x8]")
        setValues(il2cpp + Rapidfire2 + 0x4, 4, "~A8 RET")
        setValues(il2cpp + Rapidfire2 + 0x8, 16, 0.01)
        setValues(il2cpp + Rapidfire3, 4, "~A8 LDR  S0, [PC,#0x8]")
        setValues(il2cpp + Rapidfire3 + 0x4, 4, "~A8 RET")
gg.toast("ꜰᴀꜱᴛ ꜱʜᴏᴏᴛ ꜱʀ : ᴀᴄᴛɪᴠᴀᴛᴇᴅ")
end

function menu8() 
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/codm_4_2_39.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/comm.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/config2.xml.9d1921ad")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/config3.xml")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/mn_cache.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/mrpcs_a.data")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/shellcode_1021")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/tdm_cache.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/tss.ano2.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/tss_cef.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/tss_emu_c2.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/tss_lcp.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/tss_r_record.dat")
os.remove("/data/data/com.garena.game.codm/files/tss_tmp/tssmua.zip")
os.remove("/storage/emulated/0/Android/data/com.garena.game.codm/cache")
os.remove("/storage/emulated/0/tencent/Midas/Log/com.garena.game.codm")
os.remove("src/main/java/com/google/errorprone/annotations")
os.remove("src/main/java/com/google/errorprone/annotations")
os.remove("src/main/java/com/google/errorprone/annotations/concurrent")
os.remove("third_party.java_src.error_prone.project.annotations.Google_internal")
gg.toast("shit")
end

   function menu9()
 so = gg.getRangesList('libunity.so')[1].start
 py = 0x901b178
  gg.setValues({{address = so + py, flags = gg.TYPE_QWORD, value =
 "h010080D2C0035FD6"}})
 gg.toast("ɴᴏ sʜᴀᴋᴇ")
 end  
 
 function menu10()
so = gg.getRangesList('libunity.so')[1].start
py = 0x4906158
setValues(so + py, 32, "h20 00 80 D2 C0 03 5F D6")
gg.toast("ʟᴏɴɢ ʀᴀɴɢᴇ ᴇxᴇᴄᴜᴛᴇ ᴏɴ")
end

function menu11() 
so = gg.getRangesList('libunity.so')[1].start
py = 0x96D4868
setValues(so + py, 32, "h00 2C 40 BC C0 03 5F D6")
gg.toast("no reload")
end

function menu12() 
so = gg.getRangesList('libunity.so')[1].start
py = 0x8FC2084
setvalue(so + py, 32, "h00008052C0035FD6")
gg.toast("unli ammo✓")
end

function menu13() 
so = gg.getRangesList('libunity.so')[1].start
py = 0x8650ADC  
setValues(so + py, 32, "h20 00 80 D2 C0 03 5F D6")
gg.toast("buff")
end

function menu14() 
HexPatches.MemoryPatch("libunity.so", 0x5A7A3DC, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x5A7A3E4, "h200180D2C0035FD6", 32);
gg.toast("pump")
end

function menu15() 
speed = gg.prompt({"sɴᴏᴡʙᴏᴀʀᴅ ʙᴏᴏsᴛ ᴀᴅᴊᴜsᴛᴀʙʟᴇ [1; 150]"}, nil, {"number"})
if speed and speed[1] then
so = gg.getRangesList('libunity.so')[1].start
py = 0x5A9A074
setValues(so + py, 32, "h4000001CC0035FD6")
setValues(so + py + 4, 32, "hC0035FD600007A44")
setValues(so + py + 8, 16, speed[1])
so = gg.getRangesList('libunity.so')[1].start
py = 0x5A9A11C
setValues(so + py, 32, "h4000001CC0035FD6")
setValues(so + py + 4, 32, "hC0035FD600007A44")
setValues(so + py + 8, 16, speed[1])
gg.toast("  sɴᴏᴡʙᴏᴀʀᴅ ʙᴏᴏsᴛ : ᴀᴄᴛɪᴠᴀᴛᴇᴅ")
end
end

function menu16() 
HexPatches.MemoryPatch("libunity.so", 0x853C378, "h200180D2C0035FD6", 32);
gg.toast("fps")
end

function menu17() 
HexPatches.MemoryPatch("libunity.so", 0x89D2BC8, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x89D2BCC, "h200180D2C0035FD6", 32);
HexPatches.MemoryPatch("libunity.so", 0x89D2BD0, "h200180D2C0035FD6", 32);
gg.toast("SLIDE INFINITE")
end


function menu18()
so = gg.getRangesList('libunity.so')[1].start
py = 0x4848880
setvalue(so + py, 32, "h20 00 80 D2 C0 03 5F D6")
gg.toast( "Radar map✓")
end


function EXIT()
gg.setVisible(true)
gg.alert("ＹＯＵＲ ＬＵＣＫＹ ＢＩＴＣＨ")
os.exit()
end

while true do
if gg.isVisible(true) then
CODMVIP = 1
gg.setVisible(false) end
if CODMVIP == 1 then
home() 
end
end
