title表格: id; title: name of movie; type: movie, show; description; release year; age_certification; runtime; genres; production_countries; seasons; imdb_id; imdb_score; imdb_votes; tmdb_popularity; tmdb_score

credites表格: person_id; id; character/director name; character; role

合并表格（id）处理:
分组处理：
   数字类型的分组:
      imdb 和 tmdb 分成两部分;
      release_year 排序；处理按照10年一个年代;
      runtime 和 seasons 先不处理.
   字符串类型的分组：
      genres: 题材处理 matrix row: 电影名称；column: 题材种类;
      description一组: description: casefold + tokenize + 词干化;
      type 拆分成两种;
      character: 集成到以电影id为基础的表格中;
      role: 集成到以电影id为基础的表格中;
      production_countries 先不处理;
      imdb_id删除