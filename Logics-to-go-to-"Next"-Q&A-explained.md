At the core, we use a [Module](https://github.com/ncsa/ShieldPK12/blob/develop/decisiontrees/module.py) class to represent each question and answer screen. APIs are build on top of this class. 

It has various methods implemented to navigate forward and backwards based on users' answers. 

```
    def __init__(self, module):
        self.module = module
        self.max_num_q = len(self.module)
        self.min_num_q = len([m for m in self.module if "rules" not in m ])
```
Max and Min number is used to **roughly estimate** the progress.

***

```
    def get_current_page(self, question_id="1"):
```
Given an question id, this method will return the current page content

***

``` 
    def next_page(self, question_id, answer_id_list, past_qna):
```
Given the current question id and answers, this method will return the next page. If there are **skip rules** on the question, e.g. If a user chose A an answer in the past, and it has a rule that to display question **only if** user chose B, then this question will be skipped. 

To see more details on how we recursively check for skip, please look into the code of this private method: `def _skip_page(self, page, past_qna):`

***

```
   def prev_page(self, prev_question_id):
```
On the browser session storage, we maintain a stack of past answers question and answer ids. This method takes in the most recent past question id at the top of the stack, and return to that question. 


***
```
    def generate_qna_report(self, past_qna):
```
This method will generate the complete question and answers for the final report.


***
```       
    def compile_checklist(self, past_qna, reference: dict):
```
This method will generate checklist based on past question and answers. 
       

***
Feel free to test various functionality of the class by using the following code:
```
    # instantiate the class
    distancing_decision_module = Module("decisiontrees/distancing_decision.json")
    with open("decisiontrees/distancing_checklist.json", "r") as f:
        ref = json.load(f)
    past_qna = [{"QID": "4b", "AID": ["4b-iv"]}, {"QID": "4", "AID": ["4b", "4c"]}, {"QID": "3c", "AID": ["3c-i"]},
                {"QID": "3b", "AID": ["3b-iv-1"]}, {"QID": "3", "AID": ["3b", "3c"]},
                {"QID": "2b-ii", "AID": ["2b-ii-1"]}, {"QID": "2b-i", "AID": ["2b-i-3"]}, {"QID": "2b", "AID": ["2b"]},
                {"QID": "2a-ii-3", "AID": ["2a-ii-3-b"]}, {"QID": "2a-ii-2", "AID": ["2a-ii-2"]},
                {"QID": "2a-ii-1", "AID": ["2a-ii-1-a"]}, {"QID": "2a", "AID": ["2a-ii"]}, {"QID": "2", "AID": ["2"]},
                {"QID": "1c", "AID": ["1c-yes"]}, {"QID": "1b", "AID": ["1b-i"]}, {"QID": "1a", "AID": ["1a-i"]},
                {"QID": "1", "AID": ["1"]}]
```

test going to next page
```
    print(distancing_decision_module.next_page(question_id="3", answer_id_list=["3a", "3c"], past_qna=past_qna))
```

test getting the report
```
    report = distancing_decision_module.generate_qna_report(past_qna)
    print(report)
```

test compiling the checklist

```    
    checklist = distancing_decision_module.compile_checklist(past_qna, ref)
    print(checklist)
```