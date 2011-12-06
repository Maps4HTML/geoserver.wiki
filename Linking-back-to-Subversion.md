Linking back to Subverison
--------------------------

After this repository is forked, it won't maintain any reference back to the original subversion repository. Which means you won't be able to ``svn rebase`` or ``svn dcommit``. In order do link the github repository back to subversion::

  % git svn init -s https://svn.codehaus.org/geoserver
  % git svn fetch -r 16051:HEAD 