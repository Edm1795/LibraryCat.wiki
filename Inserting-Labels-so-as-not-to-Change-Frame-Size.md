This code allows for 2 important results:
1. dynamically wraps as the size of window changes (using WrappingLabel)
2. inserts the text to an initial size of frame so as to look proper from the get go. (using wraplength=set to width of frame)



class WrappingLabel(Label):
    '''a type of Label that automatically adjusts the wrap to the size'''
    def __init__(self, master=None, **kwargs):
        Label.__init__(self, master, **kwargs)
        self.bind('<Configure>', lambda e: self.config(wraplength=self.winfo_width()))

l3=WrappingLabel(f1,text='When lofty trees I see barren of leaves,'
                 'Which erst from heat did canopy the herd,'
         ,bg='grey',anchor='w',justify=LEFT,wraplength=250)
l3.pack(side=TOP, fill=BOTH)#
