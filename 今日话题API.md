接口地址： GET  /api/today_topic/

描述：获取今日话题以及话题讨论

返回：  

`{  

    'success': 1 //1 成功 0 失败  

    'topic': {  

            'id': 1,  //topic id  

            'title': '话题标题1',  //topic title  

            'description': '话题内容1',  //topic description  

            'created_date': '2018-12-14',  //topic date  

            'discussion_count': 100,  //参与讨论数  

            'click_count': 1000,  //阅读量  

 },  

 'discussions'://按点赞数，时间顺序  

        [{  

            'id': 100,  //discussion id  

            'topic_id': 1,  //topic id  

            'group_name': '菜园子一园',  //用户所在群  

            'nick_name': '生菜',  //用户昵称  

            'content': '讨论',  //用户发言  

            'created_time': '2018-12-14 12:00:00',  //发言时间  

            'cyzid': 5,  //菜园子用户id  

            'praise_count': 50000,  //点赞数  

        },{  

            'id': 101,  

            'topic_id': 1,  

            'group_name': '菜园子二园',  

            'nick_name': '生菜小粉丝',  

            'content': '讨论',  

            'created_time': '2018-12-14 13:00:00',   

            'cyzid': 8,  

            'praise_count': 1,  

        },  

        ...],  

    'msg': 'message info',  

    'errcode': 'errcode',  

}  
`


接口地址： POST  /api/delete_discussion/  
描述：删除话题讨论

Post参数：
{
    'openid': 'openid',  // 用户的openID
    'discussion_id': 10,  // 要删除的讨论的id
}

返回：
{
    'success': 1 //1 成功 0 失败
    'msg': 'message info',
    'errcode': 'errcode',
}
