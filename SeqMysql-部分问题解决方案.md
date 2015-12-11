
##update一次让某个属性自增1  
```
User.update({
  clicks: sequelize.literal('clicks +1')
,... )
```
[https://github.com/sequelize/sequelize/issues/1801](https://github.com/sequelize/sequelize/issues/1801)

##实现mysql中left join功能 :  
AModel中加入associate (hasMany B)  
查询时：
```
AModel.findAndCountAll({
  where:options,
  include: [{
    model: BModel,
    attributes: ['id'],
    required: false,
    where: {attr:'xxx'},
    as: 'b'
  }],
  limit:20,
  order:[ ['attr1', 'attr2'] ]
})
```

