# 躓いた点
## 7章
- Opscode Community，特にユーザ登録しなくても使えた．
- `knife cookbook site vendor yum`はもう使えない
  - `knife cookbook site install yum`とか．
  - [yum Cookbook - Chef Supermarket](https://supermarket.chef.io/cookbooks/yum#knife)
- epelはもうこれでは入らない
```json
{
    "run_list":[
      "yum::epel"
    ]
}
```