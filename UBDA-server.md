Welcome to the ubda wiki!

I am using ubda server

1. login to ubda server via PuttYgen.exe (download from demo video https://web.microsoftstream.com/video/9e631541-6549-4522-a5e0-4e054efd97f9 )

2. mkdir - p $HOME/sgeng
   cd $HOME/sgeng
   
3. module avail 
   module load python3.6.6 anaconda3-2022.05
   module list 

4. conda create -n torch_nlp python==3.7   

5. source activate torch_nlp

6.conda install numpy 

6. cat requirements.txt (upload requirements.txt via winSCP)

7. pip install -r requirements.txt

## configuring settings in pycharm to connect to remote server

8. cd code/

9. python hello.py