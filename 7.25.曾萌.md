1,学习了create table seckill(
'seckill_id' bigint not null auto_increment comment '商品库存',
'name' varchar(120) not null comment '商品名称';
'number' int not null comment '库存数量',
'start_time' timestamp not null comment '秒杀开启时间',
'end_time' timestamp not null comment '秒杀结束时间',
'create_time' timestamp not null comment '创建时间' default current_TIMESTAMP
primary key (seckill_id),
key idx_start_time(start_time),
key idx_end_time(end_time),
key idx_create_time(create_time)
)engine=InnoDB auto_increment=1000 default charset=utf8 comment='秒杀库存表'

insert into
  seckill (name,number,start_time,end_time)
values
  ('1000元秒杀iphone6','100','2015-11-01 00:00:00','2015-11-02 00:00:00'),
  ('500元秒杀ipad2','200','2015-11-01 00:00:00','2015-11-02 00:00:00'),
  ('300元秒杀小米4','300','2015-11-01 00:00:00','2015-11-02 00:00:00'),
  ('200元秒杀红米note','400','2015-11-01 00:00:00','2015-11-02 00:00:00'),

---秒杀成功明细表
--用户登录认证相关的信息

create art table success_killed{
'seckill_id' bigint not null auto_increment comment '秒杀商品id',
'user_phone'  bigint not null comment '用户手机号';
'state' tinyint not null default -1 comment '状态标识:-1无效 0:成功 1:已付款 2:已发货',
'create_time' timestamp not null comment '创建时间'
primary key(seckill_id,user_phone)/*联合主键*/
key idx_create_time(create_time)
}engine=InnoDB auto_increment=1000 default charset=utf8 comment='秒杀成功明细表'

Spring的简单配置,sitemash框架
2 没有跟上进度
3 继续学习昨天的计划,争取早日学完