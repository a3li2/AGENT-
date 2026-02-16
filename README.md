// ===== الاستيرادات =====
const { Client, GatewayIntentBits, PermissionsBitField, ChannelType, EmbedBuilder } = require("discord.js");
const fs = require("fs");
const express = require("express");

// ===== KEEP ALIVE =====
const app = express();
app.get("/", (req, res) => res.send("بوت شغال 24/7"));
app.listen(3000);

// ===== الإعدادات =====
const TOKEN = "MTQ2MTUyMjY1NDU0NzkzNTI3Mw.Gv6TaQ.H7r3EgmoVTzJ79w2E-BvRD6qd2ORMWKDpCagSI"; // ضع توكن البوت هنا
let prefix = "!";
let الحماية_مفعلة = false;

// ===== البيانات =====
if(!fs.existsSync("./data.json")) fs.writeFileSync("./data.json", JSON.stringify({points:{},tickets:{},warns:{},antiLinks:true,logs:null,reminders:{}}));
let data = JSON.parse(fs.readFileSync("./data.json"));
function save(){ fs.writeFileSync("./data.json", JSON.stringify(data,null,2)); }

// ===== وظيفة اللوق =====
function log(guild,msg){
  if(!data.logs) return;
  const ch = guild.channels.cache.get(data.logs);
  if(ch) ch.send({embeds:[new EmbedBuilder().setColor("Red").setDescription(msg)]});
}

// ===== CLIENT =====
const client = new Client({
  intents:[
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.GuildMembers,
    GatewayIntentBits.MessageContent,
    GatewayIntentBits.GuildVoiceStates
  ]
});

// ===== READY =====
client.once("ready",()=>console.log(`🔥 ${client.user.tag} شغال`));

// ===== الحماية =====
client.on("guildMemberAdd", async member=>{
  if(!الحماية_مفعلة) return;
  if(member.user.bot){
    const owner = await member.guild.fetchOwner();
    if(member.user.id !== owner.user.id){
      await member.kick();
      const ch = member.guild.systemChannel;
      if(ch) ch.send(`❌ بوت غير مصرح به تم طرده: ${member.user.tag}`);
    }
  }
});

client.on("roleDelete", async role=>{
  if(!الحماية_مفعلة) return;
  const audit = await role.guild.fetchAuditLogs({type:'ROLE_DELETE',limit:1});
  const executor = audit.entries.first().executor;
  const owner = await role.guild.fetchOwner();
  if(executor.id !== owner.user.id){
    await role.guild.roles.create({name:role.name,color:role.color,permissions:role.permissions});
    const ch = role.guild.systemChannel;
    if(ch) ch.send(`⚠️ ${executor.tag} حاول حذف رتبة وتم استعادتها`);
  }
});

client.on("channelDelete", async channel=>{
  if(!الحماية_مفعلة) return;
  const audit = await channel.guild.fetchAuditLogs({type:'CHANNEL_DELETE',limit:1});
  const executor = audit.entries.first().executor;
  const owner = await channel.guild.fetchOwner();
  if(executor.id !== owner.user.id){
    if(channel.type === 0) await channel.guild.channels.create({name:channel.name,type:0,parent:channel.parentId});
    else if(channel.type === 2) await channel.guild.channels.create({name:channel.name,type:2,parent:channel.parentId});
    const ch = channel.guild.systemChannel;
    if(ch) ch.send(`⚠️ ${executor.tag} حاول حذف قناة وتم استعادتها`);
  }
});

client.on("channelCreate", async channel=>{
  if(!الحماية_مفعلة) return;
  const audit = await channel.guild.fetchAuditLogs({type:'CHANNEL_CREATE',limit:1});
  const executor = audit.entries.first().executor;
  const owner = await channel.guild.fetchOwner();
  if(executor.id !== owner.user.id){
    await channel.delete();
    const ch = channel.guild.systemChannel;
    if(ch) ch.send(`⚠️ ${executor.tag} حاول إنشاء قناة بدون إذن وتم حذفها`);
  }
});

// ===== XP و Anti-Spam و Anti-Link =====
const antiSpam = {};
client.on("messageCreate",async message=>{
  if(message.author.bot) return;

  // روابط ممنوعة
  if(data.antiLinks && message.content.includes("https://")){
    if(!message.member.permissions.has(PermissionsBitField.Flags.Administrator)){
      message.delete();
      message.channel.send(`${message.author} ❌ روابط ممنوعة`).then(m=>setTimeout(()=>m.delete(),3000));
      return;
    }
  }

  // نظام النقاط
  if(!data.points[message.author.id]) data.points[message.author.id] = 0;
  data.points[message.author.id]++;
  save();

  // مكافحة السبام
  if(!antiSpam[message.author.id]) antiSpam[message.author.id]=0;
  antiSpam[message.author.id]++;
  setTimeout(()=>antiSpam[message.author.id]--,3000);
  if(antiSpam[message.author.id]>5){
    await message.member.timeout(30000);
    message.channel.send(`${message.author} 🚫 سبام! ميوت 30 ثانية`).then(m=>setTimeout(()=>m.delete(),3000));
  }
});

// ===== COMMAND HANDLER =====
client.on("messageCreate",async message=>{
  if(!message.content.startsWith(prefix) || message.author.bot) return;
  const args = message.content.slice(prefix.length).trim().split(/ +/);
  const cmd = args.shift().toLowerCase();
  const isAdmin = message.member.permissions.has(PermissionsBitField.Flags.Administrator);

  // ===== مساعدة =====
  if(cmd==="مساعدة") return message.channel.send(`
🔥 بوت شامل بالعربي

إدارة:
حظر | طرد | ميوت | ازالة_ميوت | ميوت_صوتي | ازالة_ميوت_صوتي | انذار | سجن | مسح | اقفل | افتح | بطئ | لوق_أحداث

أنظمة:
تذكرة | اغلاق | نقاط | XP | تذكير | ارسال

تخصيص:
تغيير_بادئة | تغيير_اسم | تغيير_حالة | تغيير_صورة

ترفيه:
قول | نكتة | حظ | منشن_عشوائي
`);

  if(!isAdmin && !["نقاط","XP","قول","نكتة","حظ","منشن_عشوائي","تذكير"].includes(cmd)) return message.reply("❌ ما عندك صلاحية.");

  // ===== تشغيل/ايقاف الحماية =====
  if(cmd==="تشغيل_الحمايات"){ الحماية_مفعلة=true; message.channel.send("🛡️ تم تفعيل كل أنظمة الحماية!"); }
  if(cmd==="ايقاف_الحمايات"){ الحماية_مفعلة=false; message.channel.send("🛑 تم إيقاف كل أنظمة الحماية!"); }

  // ===== لوق =====
  if(cmd==="لوق_أحداث"){ data.logs = message.channel.id; save(); message.reply("✅ تم تعيين قناة اللوق"); }

  // ===== إنذار مع سبب =====
  if(cmd==="انذار"){
    const member = message.mentions.members.first();
    if(!member) return message.reply("⚠️ الرجاء منشن العضو");
    const سبب = args.slice(1).join(" ");
    if(!سبب) return message.reply("⚠️ الرجاء كتابة سبب الإنذار");

    if(!data.warns[member.id]) data.warns[member.id] = [];
    data.warns[member.id].push({by: message.author.id, reason: سبب, date: Date.now()});
    save();

    message.reply(`⚠️ تم إنذار ${member.user.tag} للسبب: ${سبب}`);
    log(message.guild, `⚠️ ${member.user.tag} تلقى إنذار للسبب: ${سبب} من ${message.author.tag}`);

    if(data.warns[member.id].length>=3){
      const rolesToRemove = member.roles.cache.filter(r => r.name !== "@everyone");
      for(const role of rolesToRemove.values()) member.roles.remove(role);

      let roleMember = message.guild.roles.cache.find(r=>r.name==="ميبر");
      if(!roleMember) roleMember = await message.guild.roles.create({name:"ميبر"});
      await member.roles.add(roleMember);

      member.send("🚨 تم استبعادك من تيم Agent بسبب 3 إنذارات").catch(()=>{});
      data.warns[member.id] = [];
      save();

      message.channel.send(`🚔 ${member.user.tag} تم استبعاده من تيم Agent تلقائيًا`);
      log(message.guild, `🚔 ${member.user.tag} تم استبعاده بعد 3 إنذارات`);
    }
  }

  // ===== الباقي من أوامر الإدارة =====
  if(cmd==="حظر"){ const member=message.mentions.members.first(); await member.ban(); message.reply("🚫 تم الحظر"); }
  if(cmd==="طرد"){ const member=message.mentions.members.first(); await member.kick(); message.reply("👢 تم الطرد"); }
  if(cmd==="ميوت"){ const member=message.mentions.members.first(); await member.timeout(60000); message.reply("🔇 تم الميوت"); }
  if(cmd==="ازالة_ميوت"){ const member=message.mentions.members.first(); await member.timeout(null); message.reply("🔊 تم إزالة الميوت"); }
  if(cmd==="ميوت_صوتي"){ const member=message.mentions.members.first(); await member.voice.setMute(true); message.reply("🔇 تم الميوت الصوتي"); }
  if(cmd==="ازالة_ميوت_صوتي"){ const member=message.mentions.members.first(); await member.voice.setMute(false); message.reply("🔊 تم إزالة الميوت الصوتي"); }
  if(cmd==="سجن"){ const member=message.mentions.members.first(); let role=message.guild.roles.cache.find(r=>r.name==="سجن"); if(!role) role=await message.guild.roles.create({name:"سجن"}); await member.roles.add(role); message.reply("🚔 تم وضعه في السجن"); }
  if(cmd==="مسح"){ const num=parseInt(args[0]); await message.channel.bulkDelete(num); message.reply("🧹 تم المسح"); }
  if(cmd==="اقفل"){ await message.channel.permissionOverwrites.edit(message.guild.roles.everyone,{SendMessages:false}); message.reply("🔒 تم القفل"); }
  if(cmd==="افتح"){ await message.channel.permissionOverwrites.edit(message.guild.roles.everyone,{SendMessages:true}); message.reply("🔓 تم الفتح"); }
  if(cmd==="بطئ"){ const sec=parseInt(args[0]); await message.channel.setRateLimitPerUser(sec); message.reply("🐢 تم وضع بطئ"); }

  // ===== تذاكر =====
  if(cmd==="تذكرة"){ const ch=await message.guild.channels.create({name:`تذكرة-${message.author.username}`,type:ChannelType.GuildText}); ch.send("🎫 تم إنشاء التذكرة"); data.tickets[ch.id]=message.author.id; save(); }
  if(cmd==="اغلاق"){ if(data.tickets[message.channel.id]){ delete data.tickets[message.channel.id]; save(); message.channel.delete(); } }

  // ===== نقاط =====
  if(cmd==="نقاط") message.reply(`⭐ نقاطك: ${data.points[message.author.id]}`);

  // ===== تذكير =====
  if(cmd==="تذكير"){ const وقت=parseInt(args[0]); const نص=args.slice(1).join(" "); if(!وقت||!نص) return message.reply("⚠️ الاستخدام: !تذكير <ثواني> <النص>"); if(!data.reminders[message.author.id]) data.reminders[message.author.id]=[]; data.reminders[message.author.id].push({text: نص,time: Date.now()+وقت*1000}); save(); message.reply(`⏰ تم حفظ التذكير وسيصلك بعد ${وقت} ثانية`); }

  // ===== أوامر ترفيه =====
  if(cmd==="قول") message.channel.send(args.join(" "));
  if(cmd==="نكتة"){ const jokes=["مرة واحد ذهب إلى الطبيب وقال له: دكتور، أنا نسيت نفسي.","مرة واحد ذهب إلى السوق اشترى كل شيء إلا الفواتير.","مرة مدرس قال للطالب: لماذا لم تحل الواجب؟"]; const joke=jokes[Math.floor(Math.random()*jokes.length)]; message.reply(joke);}
  if(cmd==="حظ"){ const chance=Math.floor(Math.random()*101); message.reply(`🎲 حظك اليوم: ${chance}%`);}
  if(cmd==="منشن_عشوائي"){ const members=message.channel.members.filter(m=>!m.user.bot).map(m=>m.user.tag); const member=members[Math.floor(Math.random()*members.length)]; message.reply(`🎯 العضو المختار: ${member}`); }

  // ===== ارسال رسالة لكل الأعضاء =====
  if(cmd==="ارسال"){
    if(!isAdmin) return message.reply("❌ ما عندك صلاحية.");
    const نص=args.join(" ");
    if(!نص) return message.reply("⚠️ اكتب الرسالة بعد الأمر.");
    let count=0;
    message.guild.members.fetch().then(members=>{
      members.forEach(member=>{
        if(member.user.bot) return;
        setTimeout(()=>{ member.send(نص).catch(()=>{}); }, count*1000);
        count++;
      });
    });
    message.reply(`✅ جاري إرسال الرسالة لكل الأعضاء، العدد: ${count}`);
  }

});

// ===== فحص التذكيرات كل 10 ثواني =====
setInterval(()=>{
  const now=Date.now();
  for(const userId in data.reminders){
    const reminders=data.reminders[userId];
    for(let i=reminders.length-1;i>=0;i--){
      if(reminders[i].time<=now){
        client.users.fetch(userId).then(user=>user.send(`🔔 تذكير: ${reminders[i].text}`).catch(()=>{}));
        reminders.splice(i,1);
      }
    }
  }
  save();
},10000);

// ===== حماية الأعطال =====
process.on("unhandledRejection",console.error);
process.on("uncaughtException",console.error);

// ===== تسجيل دخول =====
client.login(TOKEN); MTQ2MTUyMjY1NDU0NzkzNTI3Mw.Gv6TaQ.H7r3EgmoVTzJ79w2E-BvRD6qd2ORMWKDpCagSI