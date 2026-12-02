# Linux Fundamentals — Practice Notes

Environment: Windows + WSL + Ubuntu (fill in your installed versions)

## Commands to practise

| Command | Purpose | My result / observation |
|---|---|---|
| `pwd` | Show current directory | TODO |
| `ls -la` | List files, including hidden files | TODO |
| `whoami` | Show current user | TODO |
| `date` | Show date and time | TODO |
| `uname -a` | Show kernel/system information | TODO |
| `mkdir practice` | Create a directory | TODO |
| `cd practice` | Change directory | TODO |
| `touch notes.txt` | Create an empty file | TODO |
| `echo "hello" > notes.txt` | Write text to a file | TODO |
| `cat notes.txt` | Display file contents | TODO |
| `ls -l` | View file permissions | TODO |
| `ps aux` | View running processes | TODO |

## Safe permissions exercise

Run these commands inside your own practice directory:

```bash
touch permission-demo.txt
ls -l permission-demo.txt
chmod 600 permission-demo.txt
ls -l permission-demo.txt
```

Explain what changed:

TODO: Record your observation.

## Users and processes

```bash
whoami
id
ps
```

TODO: Record what each command displayed.

## Evidence to add
- [ ] Screenshot showing Ubuntu terminal and `pwd`
- [ ] Screenshot showing the practice directory and files
- [ ] Screenshot showing before/after permissions
