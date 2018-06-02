To add a new site you just need to append a class in the folder analyzer and to return your class in the function return_Analyzer(site).

1. The class :

*(All the function are required but if you can't or don't want write some function, define the function with the parameters and pass or return None)*
``` python
class Platform_Analyzer(Thread):
	"""It's a group of fonctions to recover the videos informations"""
	def __init__(self, url_id='', min_date=0, mode='', method='0', file=None, prog=None):
		###################### 
		# The basic variable #
		######################
		self.id = url_id
		self.mode = mode 
		self.method = method 
		self.min_date = min_date
		###############################
		# Init the video informations #
		###############################
		self.url = "" # id of a video
		self.url_channel = "" 
		self.title = ""
		self.channel = ""
		self.date = ""
		self.data_file = "" 
		################
		# The function #
		################
		self.prog = prog
		self.file = file

	def Thread(self):
		Thread.__init__(self)

	def run(self):
		self.analyzer_sub()
		if self.prog != None:
			self.prog.add()

	def add_sub(self, sub):
		""" This function return the informations wich are write in sub.swy ."""
		return id + '\t' + name_of_the_channel_or_playlist

	def analyzer_sub(self):
		""" The main function  wich retrieve the informations and and write it
		in a file"""

	def old(self, url, lcl):
		""" The function wich is call with the option -o 
		This function print the old channel or the dead channel."""

	def dead(self, url):
		""" The function wich is call with the option -d 
		This function print the dead channel."""

	def stat(self, sub, name):
		""" The function wich is call with the option -s
		This function print the views and the ratio of like of a video"""
```
2. Return you class in the function return_Analyzer() :
```python
from .youtube import Youtube_Analyzer
from .platform import Platform_Analyzer # Import your class
def return_Analyzer(site):
	if site == '[youtube]':
		return Youtube_Analyzer
	elif site == '[name_of_the_platform]': # And return your class
		return Platform_Analyzer
```

And that's it. You can create a Pull Request and suggest your upgrade.