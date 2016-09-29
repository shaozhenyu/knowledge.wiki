1. 开头加 #encoding=UTF-8
2. 第一种方法没有用的话：
import sys

reload(sys)
sys.setdefaultencoding('utf8')