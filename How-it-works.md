# 使い方
Upptimeは、無料のオープンソースの稼働時間モニター及びステータスWebサイトサービスです。  
サーバを必要としないため、他のステータスページサービスとは大きく異なりすべてGitHubを利用しています。
+ GitHubのアクションは稼働時間モニターとして利用されます。
+ GitHubのIssuesはインシデントレポートに使用されます。
+ GitHubはステータスWebサイトに使用されます。

# コンセプト
## GitHubアクション-強化された稼働時間モニター
GitHubアクションを使用すると、ユーザーはワークフローを[スケジュール](https://docs.github.com/en/free-pro-team@latest/actions/reference/events-that-trigger-workflows#schedule)して、x分ごとに自動的に実行できます。最短の間隔は5分です。  
したがって、5分ごとに、UpptimeはWebサイトにアクセスし、それらが稼働していることを確認します。

また、応答時間が1日1回記録し、Githistoryにコミットします。このように、Git commit履歴を調べることで、Webサイトの応答時間の長期的な傾向をグラフ化できます。これらのグラフは、スケジューラーを使用して1日1回生成されます。

[コミット履歴の例](https://github.com/upptime/upptime/commits/master/history/wikipedia.yml)を見ることができます。

## GitHubのIssuesを利用したインシデントレポート
指定されたエンドポイントがダウンすると、UpptimeはGitHubリポジトリに新しいIssuesを自動的に開きます。  
このIssuesを使用して、「調査しているかどうか」、「ダウンタイムの原因」など、停止に関する詳細情報を追加できます。  
また、チームの特定のメンバーにIssuesに自動的に割り当て、Slackなどに通知をすることもできます。

インシデントに関する情報を追加するには、Issuesにコメントを追加します。デフォルトでは、Issuesはロックされているため、チームメンバーのみがコメントできます。Webサイトが復旧すると、Issuesは自動的にクローズされます。

[Issues#67](https://github.com/upptime/upptime/issues/67)で例を見ることができます。

