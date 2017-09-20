# Lister
A lister enumerates elements, of any type. A lister can, for example, enumerate folders, files or XML nodes.

## Defining a lister
A lister has this structure:
```
class ListAllCharacters < Lister
    def initialize(opt1)
        super()
        #Saves the option. This is not necessary, your lister coud have no constructor at all.
        set_option :string, opt1
    end

    # Main method. It yields an element.
    def list
        string     = get_option :string
        
        #Assuming that opt1 is a string, it gets all the caracter and it iterates a character at a time
        string.split("").each do |chr|
            yield chr
        end
    end
end
```

## MultiLister

A MultiLister is useful when you have nested lists and you want to create reusable listers. For example, if you want to enumerate all the commits of all the repos in a CSV file, the best way to implement this is trough a MultiLister: it will be used a Lister to enumerate all the elements in the CSV file (and it will be possible to use such a lister for all the CSV file, it will still be generic) and a Lister to enumerate all the commits (again, reusable when you need to enumerate the commits of a repo). It will be necessary to define also a ListerJoiner that, given an element of the first list, returns a Lister for such an element. In the example, given a single repo, a ListerJoiner will return an instance of the Lister of commits for the specific repo.


```
class CSVLister < Lister
  def initialize(csv)
    @csv = csv
  end

  def list
    @csv.each do |row|
      yield row
    end
  end
end

class CommitLister < Lister
  def initialize(local_folder)
    @folder = local_folder
  end

  def list
    Git.list_commits(@folder).each do |commit|
      to_y = {repo: @folder, commit: commit}
      yield to_y
    end
  end
end
```

In this case, to instantiate a MultiLister, you need to define a ListerJoiner:
```
class CSVAndCommitListerJoiner < ListerJoiner
  def join(local_folder)
    return CommitLister.new(local_folder)
  end
end

csv_commit_lister = MultiLister.new(CSVLister.new(csv), CSVAndCommitListerJoiner.new)
```

You can define nested MultiListers using multiple joiners:
```
multi = MultiLister.new(MultiLister.new(MultiLister.new(BasicLister.new, Joiner1.new), Joiner2.new), Joiner3.new)
```

Alternatively, since version 1.1.1, it is possible to use functional joiners:
```
csv_commit_joiner = joiner {|local| CommitLister.new(local)}
```