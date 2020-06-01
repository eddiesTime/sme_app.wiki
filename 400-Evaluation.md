##### Contents of the Chapter

  - [Introduction](#introduction)
  - [Evaluation Criteria](https://github.com/eddiesTime/sme_app/wiki/410-Evaluation-Criteria)
  - [Evaluation Results](https://github.com/eddiesTime/sme_app/wiki/420-Evaluation-Results)
  - [Recommendations](https://github.com/eddiesTime/sme_app/wiki/430-Recommendations)

## Introduction

I first want to remove the state management solutions `InheritedWidget`
and `Vanilla BLoC` from the following evaluation.

The reason for this decision is that with `Provider`, a solution has
been developed, which wraps the inherited widget and provides a
simplified API. The same advantages come with `flutter_bloc` which
provides the BLoC pattern with a simplified API and less overhead to
worry about.

The state management solutions will be rated from a scale from 1-3. The
rating value is defined as follows:

  - 1 represents a rating where the criterion is somehow matched or not
    matched at all
  - 2 represents a rating where the criterion is matched but does not
    “feel” good
  - 3 represents a rating where the criterion is matched better than
    “normal”

Furthermore, I will add a comment to ratings of 1 and 3 to add more
information to the score.

The chapter is separated into three sections: *(1) Evaluation Criteria,
(2) Evaluation Results, and (3) Recommendations*.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/410-Evaluation-Criteria">Next Section ></a>
</p>

<p align="center">
<a href="#contents-of-the-chapter">Back to Top</a>
</p>