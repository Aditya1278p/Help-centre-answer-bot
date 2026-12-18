HELP CENTRE ANSWER BOT: DATA

articles/ contains 40 help centre articles of Hearth Fibre, a home broadband
provider in India. One Markdown file per article. Each starts with its title,
article id (A01 to A40) and the date it was last updated.

questions.csv contains 60 questions customers typed into the help chat,
one per row:
  id, question

Output
Produce a file named answers.csv with one row per question and these columns:
  id, answer, article_ids
article_ids lists the articles the answer is based on, separated by
semicolons (for example A03;A04). Leave it empty if no article was used.
